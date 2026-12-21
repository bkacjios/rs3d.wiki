The code aims to do exactly what the 1999 game did. Where it does not, it is listed here. Most changes sit behind a build
switch ([Building](Building), "Build options"):

- `RE_FIXES`: bug fixes.
- `RE_GOG`: the two patches of the GOG/Steam release.
- `RE_ENHANCEMENTS`: new features.
- `RE_MODERN_RENDERER`: the new video driver and its options.

The standalone EXE has all four on. The hook DLL has them off, so it plays like the original. `RE_V10` is not a difference
but the older release 1.0: see [PC versions](PC-versions). Nor is `RE_N64`, the Nintendo 64 release's game code: see [Nintendo 64](Nintendo-64).

## Bug fixes (`RE_FIXES`, `RE_GOG`)

| bug in the original | fix | switch |
|---|---|---|
| Menus write past the end of the screen after a won mission; the game can crash (`d3d_LockFrameBuffer`) | write in the right place | `RE_FIXES` or `RE_GOG` |
| A busy frame writes matrices past the end of the 24 KB frame matrix pool and damages the heap; the game crashes later, often somewhere unrelated (`hal_DrawNodeList`, `hal_RenderView`). Wide screens make it likelier: more of the scene is drawn | pools of 384 KB, checked: what does not fit is left out of the frame, logged once | `RE_FIXES` |
| A very wide screen or field of view makes the visible-cell grid wider than its 64 (`RE_ENHANCEMENTS`: 128) columns and rows; nothing checks, and the grid is written past its end (`World_CullCells`) | the view's far corners stay within half a grid of the eye: only the farthest edge cells are left out | `RE_FIXES` |
| Freeing a dynamic light that got no map nodes, while the node pool is still empty, writes node 0xffff, far past the pool (`DLight_FreeNodes`) | not written | `RE_FIXES` |
| The water sample buffers hold one block per shore cell, but off-map copies of edge tiles take blocks too; nothing checks the end (`Water_DrawTile`) | past the end, a spare block (waves on those tiles may be off) | `RE_FIXES` |
| `hal_RenderView` adds to the solid list without the check every other caller makes: a full list is written one past its end | the same assert as the others | `RE_FIXES` |
| Asks for the CD (`CD_VerifyDisc`) | no CD check | `RE_GOG` |
| A long install folder overflows an 80-byte path, as GOG's default folder does (`CD_VerifyDisc`) | 128 bytes | `RE_FIXES` |
| The car cheat `KOELSCH` cannot be typed: the box fills with `-`, the code wants `_` (`Cheat_FindCode`) | `KOELSCH---` works | `RE_FIXES` |
| Pausing takes the sun out of the level for good: ships lose its light (`Hud_Draw` empties the world view's lights) | the sun stays | `RE_FIXES` |
| Typed characters can get lost (`KbdMod_TranslateKey`) | they are not | `RE_FIXES` |
| Above 30 fps the chase camera falls behind the craft and rolls faster ([`src/main/camera.c`](https://github.com/bkacjios/rs3d/blob/main/src/main/camera.c)) | same as at 30 fps at any frame rate | `RE_FIXES` |
| The timer jumps around with `setjmp`/`longjmp`, once into a buffer that was never saved (`Timer_DispatchDeferred`) | plain code without jumps | `RE_FIXES` |
| Closing the quit question with "No" leaves it on the screen until the mouse passes over it (Fett screens repaint only marked areas) | the area is repainted | `RE_FIXES` |
| Closing a yes/no box moves the mouse pointer onto another button; on the pilot screen, CREATE | the pointer stays | `RE_FIXES` |
| The pilot screen points at START but keys, stick and the quit box carry on from CREATE | they carry on from START (CREATE with no pilots) | `RE_FIXES` |
| Some values are read before they are set, so they hold leftover garbage. Most of these cases never happen in play; where they do, the original can crash | set to 0 or empty | `RE_FIXES` |

The functions in that last row: `FettGui_SetLocationDialog`, `FettMapNode_Refresh`, `Intro_Run`, `Script_Compile`,
`Script_CallFunction`, `Script_ReadCode`, `Symtab_GetValue`, `Clami_EvalOperator`, `ParseCommandLine_GetAppDescriptor`
(sound card), `Secondary_Fire` (homing missile message), `Hud_ReticlePoints`, and the half-filled materials in
`Bridge_LoadCraftIcons`, `Hangar_LoadShadows`, `Cutscene_UpdateMissiles` and `Glow_LoadTexture`.

## Different in every build

- **Random seed** (`Insane_Random`): the original adds a leftover stack value that cannot be reproduced. Here it is fixed.
- **Leftover values that are never used** get a fixed value instead of garbage, for example in `MemDebug_Realloc`,
  `Rle_GetByte`, `AnimFrame` init, `FettAnim_Draw`, `Game_GetSetting`, the World Devastator and the clippers. The game behaves
  the same.
- **Dead code** that the original compiled but could never run is written out as normal code. No effect in the game.

## New features (`RE_ENHANCEMENTS`)

| feature | original | now |
|---|---|---|
| Menu resolution | menus are always 640x480 | menus use the chosen resolution (not with Glide) |
| Resolutions | 640x480 up to 1280x1024 | everything the monitor offers; the passcode `USEDAFORCE` adds the small ones on the next visit to the video page |
| Wide screens | stretched 4:3 picture | missions, level select and hangar show more at the sides; the HUD keeps its shape; menus get black bars. "Wide screen" on the video page (with `RE_MODERN_RENDERER`) turns it off for the original's stretched 4:3, from the next mission |
| Pause menu and subtitles | text shrinks at high resolutions | text grows with the screen |
| HUD lives and ammo digits | shrink at high resolutions | grow with the screen's height |
| Naboo Starfighter | never shown on the level select | shown, with its own icon |
| Changing resolution | applies after leaving the page | applies at once |
| Sound delay | 340 ms (680 ms on NT) | 100 ms |
| Losing focus | game and sound pause | game keeps running, input is ignored |
| Display | exclusive full screen | borderless or window; Alt+Enter or F11 switches; Alt+F4 quits. `RE_WINDOWED=1` starts in a window, `RE_WINDOWED=0` gives the original |
| Mouse | always captured; menu cursor adds up movements | captured only in missions; menu cursor follows the system cursor |
| Window icon | Windows default | the game's own icon |
| Frame rate | many things speed up above 30 fps (craft bobbing, throttle, shots, missiles, debris, shadows, demos...) | they run at 30 fps speed at any frame rate; demos keep the original steps |
| Level of detail | hills and models switch to simpler shapes a short way off, and change shape as they come nearer | the same by default; the video page's check boxes "Full terrain" and "Full models" draw them at full detail at any distance; with Full terrain the terrain's pool of vertex normals then holds all 25 of every cached tile (the game's: 10, so far tiles had to stay coarse), as many as its 16-bit numbers allow |
| Shot probe droids | the shadow turns, shrinks and flips on the ground as the droid tumbles | the shadow keeps the droid's heading from when it was hit |
| Joysticks with `RE_SDL` on Windows | DirectInput only, misses Steam Input pads | SDL |
| Force feedback with `RE_SDL` | Immersion's effects on a DirectInput force feedback stick (`IFORCE2.dll`) | rumble on pads and joysticks through SDL, a strength and length per effect |
| Gamepad controls | set up like a flight stick | a layout for Xbox-style pads (table in [Running](Running)); half-pulled triggers are extra buttons |
| Gamepad in menus | stick only, up goes down in 3D menus, no Start | D-pad and Start work, up is up |
| Quick taps in menus | taps within 350 ms are lost | every tap counts; holding repeats every 350 ms |
| First move on a settings page | goes the wrong way (from AUDIO, right went to VIDEO) | goes the right way (to KEYBOARD) |
| Joystick page | "BUTTON 3", "X AXIS" | the pad's own names: A, B, LB, D-PAD UP... |
| Looking around with an axis | only works right and down; camera springs back left and up | works both ways |
| Closing the window in menus | game keeps running in the background | game quits |
| Master volume | none | on the audio page and the pause menu |
| Sound device | the first one that works | picked on the audio page ("AudioDevice", by name), from the next start; the native Linux build lists SDL's devices |
| Joystick or pad | the launcher's "JoystickGUID", else the first | picked on the joystick page at once ("Pad" and "PadNumber", by name, since SDL's numbers change between starts) |

## New video driver (`RE_MODERN_RENDERER`)

| feature | original | now |
|---|---|---|
| Video page | resolution, brightness, gamma, V-Sync | also renderer (Direct3D 11/12, OpenGL, Vulkan), display mode, antialiasing, texture filter, lighting, ambient occlusion, and the check boxes Distance fog, Wide screen, Full terrain and Full models. The right column is wider and grouped under the titles Display and Graphics; brightness and gamma move down to make room |
| Full screen | — | a third display mode that changes the monitor's resolution; true exclusive with Direct3D 11 and 12 |
| Window size | — | resizable, remembered |
| See-through texture edges | colored outline when smoothed (red around people in the hangar) | clean edges |
| Lighting | on the CPU; light from explosions and lasers is worked out once per normal, so neighbouring corners get the same | "original" keeps that; "per vertex" and "per pixel" light every corner or pixel on the GPU, smoother |
| Shadows | round or craft-shaped patches on the ground under ships, walkers and troopers | lighting "ray traced": per pixel, plus real sun shadows from every solid object onto everything, in place of the patches |
| Ambient occlusion | none | "AO" on the video page, with any lighting: SSAO, HBAO or GTAO darken creases, corners and the ground under things, worked out on the screen from how far each pixel is (`fs_post.sc`) and blurred with the sun shadows. Off by default. Replaces the ray-traced "ray traced + AO" lighting, which was too slow; a saved "ray traced + AO" becomes "ray traced" with GTAO |
| Gamma | the video page's gamma slider only with a Direct3D 6 driver that can set a gamma ramp, (i/255)^(1/gamma): already brighter at the default 1.3 | also with the modern renderers, applied as the picture goes into the window; the default 1.3 leaves the picture as it was, and the slider brightens or darkens from there (picture^(1.3/gamma)). A pilot saved without gamma (-1) gets the default 1.3 where it can now be set |
| Fog | by the depth (Direct3D 6's fog): the same over a plane across the view, so turning the view uncovers at the edges of the picture what was in the fog straight ahead | "Distance fog" on the video page: by the distance from the eye, per pixel, so it does not change as the view turns. Off (the default) keeps the depth. The sky and 2D keep theirs, and so do the opening logos, which fade into the fog on purpose |
| Hangar shadows | craft-shaped patches on the floor; the hangar has no lights | lighting "ray traced": a light from above of our own, the crafts' real shadows on the floor in place of the patches |
| Clipping 3D polygons | done on the CPU; colors along a cut edge rounded to whole steps | done on the GPU; a polygon through the near plane is cut at a slightly different spot. 2D and sky stay as before |

Settings are stored in `HKEY_CURRENT_USER\Software\Rogue Squadron RE` (or `rogue_re.ini` with `RE_SDL`), for all pilots.

## C library in the standalone EXE ([`src/re/libs.c`](https://github.com/bkacjios/rs3d/blob/main/src/re/libs.c))

Math, sorting, zlib, libjpeg and GIF decoding match the original bit for bit ([`tests/insane/t_libs.c`](https://github.com/bkacjios/rs3d/blob/main/tests/insane/t_libs.c)). The rest:

| what | original | standalone |
|---|---|---|
| Heap checks | guard bytes checked when freed | written, not checked |
| `printf` | 3-digit exponents, `%n` works | system's version; the game uses neither |
| Math errors | sets `errno` | does not; the game never reads it |
| `atoi` past 32 bits | wraps around | stops at the limit |
