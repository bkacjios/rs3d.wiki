Rogue Squadron's renderer is Factor 5's "HAL", a library ported from the N64 game. The game
never calls Direct3D or Glide. It calls `hal_*` functions (hal.c, hal_misc.c, hal_material.c,
hal_hook.c), which compile the scene into a **byte-coded display list (DL)**. At the end of the
frame one of two backends executes the DL:

| Backend | Files | Selected by |
|---|---|---|
| Glide 2 (3dfx) | glide.c, glide_glue (`glide2x.dll` loaded at run time) | `g_halDriverType` (0x00790830) = 0 |
| Direct3D 6 | d3d.c, d3d_texture.c, ddraw.c (IDirectDraw4, IDirect3D3, IDirect3DDevice3) | `g_halDriverType` = 1 |

Every backend-specific HAL function is a two-way switch on `g_halDriverType`. A Vulkan port
needs to replace **only the backend layer**: the DL executor, texture functions, mode setup,
flip, framebuffer lock and gamma. The scene compiler (hal.c) and the DL format can stay.

Types: `decomp/types/21_hal.h` (HAL), `23_d3d.h` (D3D state), `20_dx.h` (COM).
Addresses below are in the original EXE. Most HAL functions are MSVC `__fastcall`: the first two
integer or pointer arguments go in ECX and EDX, floats and the rest go on the stack, and the
callee pops.

## 1. Frame lifecycle (called by the game loop)

```
hal_BeginFrame()                 0056a210  reset lists, flip matrix/sprite pools, begin DL
for each viewport v:
    hal_RenderView(&v->hal)      0056d110  compile the view (see 2)
    hal_FinishView()             0056e330
hal_EndFrame()                   0056e7e0  link + terminate DL, run it on the backend, flip
hal_GetFrameTiming(&t)           0056a0f0  seconds (rdtsc based)
```

`hal_EndFrame`:
1. `hal_TerminateFrameDL` (0056e780). `hal_LinkFrameDL` (0056e340) appends, for each view,
   `DLOP_CALL` to every opaque list, then to the translucent lists from back to front (64 depth
   buckets per view). After that come the debug font text (`hal_EmitDebugText`) and `DLOP_END`.
2. Backend execution: D3D `d3d_ExecuteDL` (00578c60) runs BeginScene, the interpreter, then
   EndScene. Glide runs 00573d50 / 00573da0.
3. Flip: D3D `d3d_Flip` (00578c10) calls `Flip(NULL, DDFLIP_WAIT [| DDFLIP_NOVSYNC])`. On
   `DDERR_SURFACELOST` it restores the surfaces. Glide calls `grBufferSwap`.
4. It frees the DL chains queued by `hal_UncacheObject`, then updates the timing stopwatches.

Threading: `g_halRenderSemaphore` (006d0224) is held while the DL is built and executed
(`hal_RenderLock` / `hal_RenderUnlock`). A 10 ms multimedia timer (`hal_HookInit`, 0057c780)
calls up to 8 registered `HalHookFn` (`hal_AddHook` / `hal_RemoveHook`) on another thread.
The game uses these hooks for input and audio polling. `hal_LockFrameBuffer` is serialised by
`g_halFBSemaphore`.

## 2. Scene model and compilation

```
HalView (a stack local built by the game's render code at 00429778 and passed to hal_RenderView;
         NOT the Viewport record at 0x00705000)
  +0x00 HalNode *root      scene graph (next/children lists, HalMatrix local at +0x1c)
  +0x04 HalLight *lights   view lights
  +0x08 2D bitmap list
  +0x10..0x1c width, height, centerX, centerY (ints, pixels)
  +0x20 fov (deg), +0x24 zNear, +0x28 zFar
  +0x2c HalMatrix view matrix (world -> view; used by hal_SphereInView and hal_CompileObject)
HalNode.objects -> HalObject list (flags at +0x0c select mesh / sprites / heightmap)
```

`hal_RenderView` emits the per-view state ops, then walks the tree with `hal_DrawNodeList`
(0056d020):
- per-view ops: `DLOP_BEGIN_VIEW`, `DLOP_VIEWPORT`, `DLOP_SCREEN`, `DLOP_PROJECTION`, and
  `DLOP_CLEAR` / borders
- view lights: `DLOP_LIGHT b1=1`
- the walk concatenates matrices on the CPU. For each node with objects it stores the
  modelView and its inverse (`0x60` bytes) in the double-buffered frame matrix pool
  (`g_halMatrixPoolCur`).

For each object, `hal_DrawObject` (0056c020) does the following:
- If `HALOBJ_CACHED` is set and the DL is valid, it reuses `obj->solidDL` / `obj->transDL`.
- Otherwise it compiles them through `hal_BuildObjectDL`: mesh `hal_BuildMeshDL` (0056b560),
  sprites `hal_BuildSpriteDL` (0056c2f0), heightmap `hal_BuildHeightmapDL` (0056ce40).
- It adds `{dl, modelView, viewToModel, obj}` to the solid list (max 0x400), and the
  translucent part to a depth bucket (max 0x200).

Mesh compilation converts N64-style packed polygon records (`hal_EmitPolygon`, 0056a430) into
DL primitives. It sorts opaque polygons by material: one state block per material change, then
all its triangles. Each object DL starts with:
- `DLOP_RENDER_MODE`: point filtering, fixed depth (sky), fog enable, fog start
- `DLOP_LOAD_MATRIX`: modelView
- `DLOP_LIGHT_MATRIX` + object lights + `DLOP_LIGHTING`, if lit
- `DLOP_VERTICES`: the vertex array, s16 8.8 fixed or f32; it is transformed once per object

Primitives then index into that array.

### Object flags (`HalObject.flags`, 0x0c)
| Bit | Meaning |
|---|---|
| 0x4 | instance (geometry shared via +0x08) |
| 0x8 / 0x10 | cache the compiled DL / DL valid |
| 0x260 | rebuild every frame |
| 0x8000 | point sampling |
| 0x10000 | no fog |
| 0x20000 / 0x40000 | no z-test / no z-write |
| 0x80000 | fixed depth + own fog distance (+0x1c) |
| 0x1c00000 | render-mode table index |
| 0x40000000 | sprite list |
| 0x80000000 | heightmap |

## 3. Display list format

Blocks of 0x1000 bytes (`HalDLBlock {next, prev, data[]}`); `0xFF` = continue in the next
block. A command is a 4-byte header `{u8 op, u8 b1, u16 w2}` followed by its payload.

| Op | Size | Meaning |
|---|---|---|
| 00 | 4 | end / return |
| 01 | 8 | jump to ptr |
| 02 | 8 | call ptr (depth 9) |
| 03 | 8 | clear viewport: b1 colour, b2 depth, rgba |
| 04 | 0x14 | viewport rect s16 x0,y0,x1,y1; f32 zNear, zFar (also sets fog range) |
| 05 | 8 | clip matrix = projection * HalMatrix* |
| 06 | 8 | projection HalMatrix44* |
| 07 | 0x14 | render mode: b1 dither/quality; flags 1 point filter, 2 fixed depth, 4 fog; fogStart, near/fogDist, 2 depth params |
| 08 | 4 | sort pass (b1) |
| 09 | 4 | depth: b1 z-test (LESSEQUAL / ALWAYS), b2 z-write |
| 0A | 4 | untextured material (u16) |
| 0B | 0x14 | vertices: b1 0 = s16x3+pad (x/256), 1 = f32x3; ptr, normals, count, normal count |
| 0C | 0x14 | screen centre x, y, width, height |
| 0D | 4 | cull: 0 none, 1 back faces |
| 0E | 4 | blend: 0 opaque, 1 SRCALPHA/INVSRCALPHA, 2 ONE/ONE |
| 0F | 4 | textured material (u16): bind texture, clamp, colour key / alpha test, filter, uv scale/bias |
| 10 | 4 | texture env: b1 1 modulate, 0 decal |
| 11 | 4 | begin view: z enable, perspective, gouraud |
| 20/21 | 0x20/0x38 | triangle gouraud (u16 v[3], u16 n[3], rgba[3]) / + uv[3] |
| 22/23 | 0x14/0x2c | triangle flat / + uv |
| 30/31 | 0x28/0x48 | quad gouraud / + uv (drawn as a fan) |
| 32/33 | 0x14/0x34 | quad flat / + uv |
| 40 | 0x28 | 2D rect: x0,y0,x1,y1,u0,v0,u1,v1, rgba (HUD, fonts, bitmaps) |
| 41 | 0x34 | heightmap patch (terrain / water grid) |
| 50 | 0x5c | light (HalLight, b1 1 = view light) |
| 51 | 4 | drop object lights |
| 52 | 4 | lighting enable |
| 53 | 8 | light matrix |

Primitive `polyFlags` (+4): 0x40 lit (use normals), 0x02 per-vertex alpha. Colours are RGBA
bytes. UVs are floats in texel-normalized space: the backend multiplies them by the texture's
uv scale and adds its bias.

## 4. Vertex pipeline (backend side)

The game does **all** transform, clipping, lighting and fog on the CPU. The D3D backend uses
pre-transformed vertices only (`D3DFVF_TLVERTEX` 0x1c4, `D3DTLVERTEX` 0x20 bytes):
1. `DLOP_VERTICES`: `d3d_TransformVertices` (005796b0) multiplies by the clip matrix into
   `g_d3d.clipVerts` (0x28 bytes each, clip code at +0x24).
2. Primitives: `d3d_DrawTriangle` / `d3d_DrawQuad`. If all vertices are inside, it projects
   (`d3d_ProjectVertex`): sx = cx + x/w*halfW, sz from zNear/zFar, rhw = 1/w. It sets colour
   and specular, then `DrawPrimitive(TRIANGLELIST or TRIANGLEFAN, 0x1c4, …, 0x1c)`. Otherwise
   it clips homogeneously (`d3d_ClipTriangle`).
3. Fog is per vertex in specular alpha: `255 - (z - fogStartZ) * fogScale`, with
   `D3DRENDERSTATE_FOGENABLE` and the colour from `hal_SetFog`.
4. Fixed-depth objects (sky) use constant `z` / `rhw` (`g_d3d.fixedZ`, `fixedRhw`).
5. Lighting: `light_ShadeVertices` (00581510) handles directional, point and spot lights in
   object space (`light_Prepare` transforms the lights with the `DLOP_LIGHT_MATRIX`).

A Vulkan backend can keep this CPU path (a dynamic vertex buffer of screen-space vertices,
orthographic projection, depth from `sz`) or move transform and clip to a vertex shader. In
that case use the clip matrix from op 05 / 06, and evaluate fog and lighting in shaders with
the same formulas.

## 5. Render state summary

| HAL | D3D6 | Glide 2 |
|---|---|---|
| z-test / z-write (op 09) | ZFUNC LESSEQUAL / ALWAYS, ZWRITEENABLE | grDepthBufferFunction, grDepthMask |
| z-buffer | ZENABLE TRUE or USEW if WBUFFER cap; z-buffer depth = the deepest enumerated format (NVIDIA TNT: = bpp) | w-buffer |
| blend (op 0E) | ALPHABLENDENABLE + SRC/DEST blend | grAlphaBlendFunction |
| cull (op 0D) | CULLMODE NONE / CW | grCullMode |
| texture env (op 10) | TEXTUREMAPBLEND MODULATE / DECAL (stage 0 COLOROP) | grTexCombine |
| point filter | TEXTUREMAG/MIN POINT vs LINEAR | grTexFilterMode |
| alpha test / colour key | ALPHATESTENABLE, ALPHAREF, or COLORKEYENABLE when no alpha test | grChromakeyMode |
| fog | FOGENABLE, FOGCOLOR, vertex fog in specular alpha | grFogMode / per-vertex fog |
| dither | DITHERENABLE from op 07 b1 | grDitherMode |

## 6. Textures and materials

- **Materials**: `g_halMaterials[0x800]` (0x0079ae80, `HalMaterial` 0x24 bytes). Fields: flags
  (bit0 textured), backend texture handle, uv scale, and a 16-char name. Index 0 is
  `mat_default`.
- **Material functions**: `hal_MaterialCreate` (00569900) and `hal_MaterialFind` (by name).
  `hal_MaterialFree` frees the texture when its last user goes away.
- **Source images** (`HalTexInfo`): up to 8 mip pointers, an RGB palette, w/h, a mip count,
  an alpha-plane shift, flags and a colour key.

Source kinds (flags & 0xf):

| Value | Kind |
|---|---|
| 0 | CI4 |
| 1 | CI8 |
| 2 | RGBA5551 |
| 3 | RGBA8888 |
| 4 | I4 / IA4 |
| 5 | I8 / IA8 |

Texture flags:

| Flag | Meaning |
|---|---|
| 0x400 / 0x800 | separate 8-bit / 4-bit alpha map in `mip[1]`, scaled by `1<<shift` |
| 0x1000 | single level |
| 0x2000 | alpha from intensity |
| 0x4000 | colour key |
| 0x8000 | has alpha |

- **D3D textures** (d3d_texture.c):
  - Init enumerates texture formats and picks, for each source kind, the closest format by bit
    distance (`g_d3dFmt*`).
  - Surfaces are created with `DDSCAPS2_TEXTUREMANAGE`, so the runtime manages video memory
    (no game-side eviction).
  - A texture is a power-of-two surface no smaller than the device minimum, with only one mip
    level.
  - The pixel converters are `hal_Blit*` (0057c8e0..00581030).
  - CI textures with alpha or a colour key are expanded to an alpha RGB format; otherwise they
    keep an `IDirectDrawPalette`.
  - UV scale = (srcW-1)/surfW. A bias of 0.5/(n-1) is added on some cards (quirk table at
    0x0063b248).
- **Glide textures**: TMU memory is managed by the HAL. See `22_glide.h` / glide notes.
- **Animated textures** (tex_anim):
  - `hal_TexAnimBegin` fills a `HalTexLock`, then each frame is pre-converted with
    `hal_TexAnimConvertFrame`.
  - `hal_TexAnimUpload` copies the converted frame into the texture with Lock/memcpy/Unlock
    and updates the palette.
  - `hal_TexRotatePalette` does palette cycling.

For Vulkan:
- Convert sources once to RGBA8 (or keep CI with a palette texture for palette cycling).
- Store the uv scale/bias per texture.
- Implement the texanim upload as a staging copy.

## 7. Display mode, initialisation, shutdown

- **Init**: `hal_Init(w, h, bpp, borderTop, borderBottom, …, driver, …)` (0056eb10).
  1. Backend init: D3D `d3d_Init` (0057c1a0), which runs `ddraw_Init` then `d3d_SetMode`.
  2. `hal_InitCommon` (0056ec00) sets the globals, `mat_default`, the pools and the debug font.
- **Display globals**: `g_halWidth/Height/BorderTop/ModeHeight` (0x007907e0..). The physical
  mode height is `h + top + bottom`. The letterbox borders are cleared each frame
  (`hal_EmitBorders`).
- **D3D `d3d_SetMode`** (0057bbf0):
  1. `SetCooperativeLevel(hwnd, 0xc11)` (exclusive fullscreen), then `SetDisplayMode(w, h+top+bottom, bpp)`.
  2. Primary flip chain with 1 back buffer, then `QI(IDirect3D3)`.
  3. Temporary HAL device to read caps.
  4. `EnumZBufferFormats`, create the z-buffer and attach it.
  5. `CreateDevice(IID_IDirect3DHALDevice, back buffer)`, then `CreateViewport` / `AddViewport` / `SetCurrentViewport`.
- **Mode change**: `hal_SetMode` (0056edd0). `hal_TakeModeChanged` reports that a mode was
  lost.
- **Suspend / resume**: `hal_Suspend` / `hal_Resume` (app focus).
- **Gamma**: `hal_SetGamma(f32)`, which uses `IDirectDrawGammaControl` when DDCAPS2 has 0x100000.
- **Shutdown**: `hal_Shutdown` (0056ee50).

## 8. Other entry points the game uses

| Function | Purpose |
|---|---|
| hal_SetFog(rgb, start, end) / hal_SetFogColor / hal_EnableFog | global fog; per-object fog distance via `hal_SetFogDistance` |
| hal_SetBorderColor / hal_SetClearRect / hal_SetClearRectList | letterbox and clear rects |
| hal_LockFrameBuffer(back, info) / hal_UnlockFrameBuffer | CPU access to the 16-bit framebuffer (movies, screen wipes) |
| hal_CaptureScreen | 24-bit screenshot |
| hal_DebugPrint / hal_DebugPutChar | debug text overlay |
| hal_CompileObject / hal_UncacheObject / hal_ClearObjectViewFlags | object DL cache control |
| hal_SphereInView | frustum culling helper |
| hal_Mtx*, hal_Vec*, hal_Quat* (0x005682e0..) | math library (fastcall, HalMatrix = 3x3 + translation) |
| asys_* (00583920..) | skeletal keyframe animation (walkers), used through AnimSystem.c |

## 9. Quirks to keep

- `hal_TexCheckFlags` ignores the backend result and always returns 1.
- The D3D texture converters write with pitch = surface width and ignore `lPitch`.
- The D3D path rejects textures with more than one mip level. Glide supports mipmaps.
- On NVIDIA TNT, the z-buffer depth must equal the colour depth (`g_d3d.flags & 0x80`).
- TexAnim_Init allocates count*0x1c bytes for 0x10-byte records.

## 10. Source map and behaviour notes (decompiled so far)

Files: [`src/hal/hal_misc.c`](https://github.com/bkacjios/rs3d/blob/main/src/hal/hal_misc.c) (math, culling, splines), `hal_hook.c` (timer hooks), `hal_material.c`
(material slots), `hal_tex.c` (texture/material backend dispatch), `hal.c` (DL block alloc, uncache
queue, setters, stopwatches), `hal_frame.c` (timing, per-frame reset, render-mode/viewport/clear/border
emitters), `hal_scene.c` (hal_DrawObject / hal_DrawNodeList / hal_CompileObject),
[`src/dx_glue/d3d.c`](https://github.com/bkacjios/rs3d/blob/main/src/dx_glue/d3d.c) (D3D state ops, flip).

- **Timer thread** (`hal_hook.c`): `hal_HookInit` starts a 10 ms periodic multimedia timer. Each tick
  takes `g_halHookSemaphore`, calls every non-NULL `g_halHooks[0..7]`, releases it. Shutdown sets
  `g_halHookQuitEvent`; the next tick closes the semaphore, kills the timer, `timeEndPeriod(10)`, and
  sets `g_halHookDoneEvent`, which `hal_HookShutdown` waits for. A Vulkan backend does not need any of it
  unless the game still registers hooks.
- **Materials**: slot flags 0 = free, bit0 = textured. `hal_MaterialCreate(idx, tmpl, tex, reset, reuseTex)`
  (5 args: reset restores defaults flags=2 scale 1.0; reuseTex passes the old texture handle so the backend
  replaces the texture in place). `hal_MaterialReload` keeps the texture when size matches (the flag check
  `hal_TexCheckFlags` always succeeds). `hal_MaterialFree` frees the backend texture only when no other
  slot shares the handle. Backend contract for textures: create(old, mips, palette, w, h, flags, mipCount,
  alphaShift, colourKey*, name) -> handle/0xffff, free, getSize, flagsEqual, getPalette, getFormatDesc,
  rotatePalette, animLock/unlock (see 21_hal.h HalTexLock).
- **DL block chains**: `g_halDLHeadPtr`/`g_halDLTailPtr` (00741d40/00743160) hold the *addresses* of the
  head and tail variables of the chain being built. The frame chain heads are `00743168[parity]` with the
  shared tail at `0073d7d8`; a cacheable object redirects them to `obj->dlBlocks`/`obj->dlTail`
  (`hal_ObjectBeginDL`). `hal_DLAllocBlock` appends a 0x1008-byte block; every emitter writes
  `DLOP_NEXT_BLOCK` and switches block when the command does not fit (`g_halDLEnd` = block + 0xfff).
- **Frame start** (`hal_BeginFrame`): frees the chain that parity used two frames ago, resets counters,
  switches the 0x6000-byte matrix pool, clears the 16 x 0x180-byte translucent bucket tables, and tells
  the backend (Glide texture cache next frame).
- **Object submission** (`hal_DrawObject`): `HalObject.flags` INSTANCE (4) uses `obj->source`'s compiled DL;
  CACHE (8)/CACHED (0x10) keep the DL between frames; DYNAMIC (0x260) forces a rebuild every frame. Opaque
  DLs go to `g_halSolidList` (max 0x400), translucent ones to `g_halTransBuckets[view*0x60 + bucket]` with
  bucket = clamp(trunc(modelView.t.z*256)/512, 0, 63), nodes in `g_halTransList` (max 0x200).
  `hal_DrawNodeList` walks the node tree: modelView = parent * local, viewToModel = inverse(local) *
  parentViewToModel, copies both into the matrix pool when the node has objects.
- **Clear and borders**: `DLOP_VIEWPORT` (z range 0.5..1.0) followed by `DLOP_CLEAR` per rectangle.
  Clear rects (`hal_SetClearRectList`, `{u32 count; s16 rect[4]...}`, y relative to the top border) are
  clipped to the current viewport; without a list the whole viewport is cleared. `hal_EmitBorders` clears
  the four bands around the 3D view (insets at 00790822..00790828, colour 0079082a..c).
- **Render mode** (`hal_EmitRenderMode`): flag bit0 point sampling (obj 0x8000), bit1 fixed depth (0x80000),
  bit2 fog (global fog on and obj NOFOG clear). `dither` byte = default (`hal_SetDefaultRenderMode`) or
  the quality table entry (flags>>22 & 7). Depth range = view zNear/zFar (0.2..1.0 without a view).
- **Fog** (D3D): `d3d_SetFogRange(start, end)` stores `fogStart = start`, `fogEnd = 32/end + start`; the
  vertex-fog path computes normalised z (`d3d_NormalizeZ`) and `fogScale = 255/(endZ-startZ)`.
- **Stopwatches**: RDTSC based; seconds = cycles / (MHz * 1e6). The flip and total stopwatches are -1/-1
  until started; `hal_GetFrameTiming` returns the time since its previous call in `sinceLastCall`.

### 10.1 Mesh, sprite, view and frame-link compilation (src/hal/hal_mesh.c, hal_sprite.c, hal_view.c, hal_link.c)

- **Polygon records** (`hal_EmitPolygon`, 0056a430): dword0 flags (0x80 cull bit, 0x40 lit, 0x30 shading
  mode, 8 quad, 4 textured, 2 translucent, 0x100 skip, 0x10 or (flags&0x60)==0x60 decal); dword1 holds six
  6-bit offsets in dwords (uv, normals, colours, vertex indices, record length); dword2>>16 is the material.
  Shading class: flat, face normal with per-vertex colours, per-vertex normals with colour[0], full gouraud.
  Ops: tri 0x20..0x23, quad 0x30..0x33. DLOP_CULL is emitted when bit 0x80 differs from the previous polygon.
- **Sorting** (`hal_BuildMeshDL`, 0056b560): opaque bucket index = texture*2+2 (0/1 untextured, bit 0 =
  decal); translucent bucket index = view depth of the first vertex (0..0x1ff) plus 0x200 for decals.
  Opaque DL: render mode, LIGHTING, VERTICES, then buckets in ascending index with SORT_PASS and a material
  op whenever the material changes. Translucent DL goes from bucket 0x3ff down to 0. Colour-keyed textures
  are treated as translucent unless `g_79081a` is set.
- **Sprites** (`hal_BuildSpriteDL` 0056c2f0, `hal_EmitSprite` 0056c7e0): each sprite writes 4 view-space
  vertices (12 floats) into the per-parity sprite pool and emits VERTICES plus QUAD_FT (order 0,1,3,2).
  Flag bits: 1 rotate, 2 velocity-aligned (uses pos2), 0x200 own colour, 0x400 rotate 90, 0x800 flip U,
  0x1000 flip V. Quirk: for opaque sprites only the head of each texture bucket is emitted.
- **Heightmaps** (0056ce40): one DLOP_HEIGHTMAP (0x34 bytes) per patch; the material byte quirk is kept.
- **View setup DL** (`hal_RenderView`, 0056d110): BEGIN_VIEW, SCREEN, PROJECTION (the matrix built by
  `Mtx44_Perspective`, 00568270: m[0]=s/aspect, m[5]=s, m[10]=1/d, m[11]=-zNear/d, m[14]=1/zNear,
  s=1/(tan(fov/2)*zNear), d=zFar-zNear), clear rects and borders, VIEWPORT, view lights, END.
- **Bitmaps** (`hal_EmitBitmap` 0056d580): tiles become RECT2D ops in their own DL, registered in
  `g_7481a0[]` (opaque) or the translucent bitmap buckets at 00796760.
- **Frame link** (`hal_LinkFrameDL` 0056e340): per view, in order: setup DL, underlay bitmaps, solid
  entries, translucent buckets 0x3f..0 (far to near), overlay bitmaps, translucent bitmap buckets. Each
  object entry is `LOAD_MATRIX (modelView, or identity 0063b010)`, then if it has a viewToModel
  `0x53 LIGHT_MATRIX` plus one `0x50 LIGHT` op per object light (0x5c bytes), then `CALL dl`. The tail slot
  `g_73dbe0` is left unwritten and becomes a JUMP when the next link starts. `hal_TerminateFrameDL` adds the
  debug text and END.
- **hal_EndFrame** (0056e7e0): takes the render semaphore, then for D3D: flip first (shows the previous
  frame), then `d3d_ExecuteDL(frameDL head)`, then releases. The new frame is therefore displayed one flip later.
- **x87 returns**: `hal_VecNormalize/NormalizeTo` return the length in st(0); `Math_*` are `__stdcall`,
  results in st(0); `Math_Atan2(y, x)` returns [0, 2pi).
