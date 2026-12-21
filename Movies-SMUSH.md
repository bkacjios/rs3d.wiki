Status: reconstructed from `rogue_game.exe` (INSANE `ANIMATE\{Frame,Pcplay,Pageres}.c`,
`FLOBJECT\D_bloc16.c`, crazyBastard `videoRogue\Pcvidi.c`) and checked against every `.SNM` file
in the bundles with a reference decoder (all frames decode, stream lengths match, images are
correct). Types: `decomp/types/74_video.h`. Source: `decomp/src/Libs/insane/source/ANIMATE/`,
`.../FLOBJECT/D_bloc16.c`, `decomp/src/Libs/crazyBastard/source/videoRogue/Pcvidi.c`.

## 1. What the game uses it for

There are no FMV cutscenes in this build. SMUSH is used only for the animated front-end
backgrounds (Fett front-end, `swe_anim` objects in `Fett/source/O_anim.c`):

| File (in BUNDLE.000) | Size | Frames | Picture | Subcodecs (count) |
|---|---|---|---|---|
| `DATA\SMUSHDATA\MUSHYSMUSHY\SCREEN2..7.SNM` (6 files) | 1.2 MB each | 30 | 504x375 | 0, 2, 3 |
| `DATA\FETT\ROGUE\ANIMS\COVER.SNM` | 2.2 MB | 31 | 640x480 | 0, 2, 4 |
| `DATA\FETT\ROGUE\ANIMS\SCREENTEST.SNM` | 1.2 MB | 30 | 504x375 | 0, 2, 3 |

All are 15 fps (SHDR frame time 66667 us), RGB565, one `Bl16` chunk per frame, no audio
(no `Wave`/`PSAD`/`IACT`), no `NPAL`. `ANNO` holds the encoder settings
(`MakeAnim animation type 'Bl16' parameters: 27500;32500;100;1;25;50;0;0;25;0;`).
`COVER.SNM` loops: its last FRME holds two Bl16 chunks (a key frame again).

The 42 `.SAD` files (`FETT\GENERAL\SOUNDS\*.SAD`) are SAUD sound files
(`SAUD{STRK(14 bytes), SD6M (16-bit PCM), FLAG, SHDR(rate 0x5622 = 22050)}`). No code in
`rogue_game.exe` parses SAUD (no tag constants anywhere); the player acquires `SOUND.lipsync`
but no module publishes a `SOUND=` service, so the audio paths of the player are dead code.

## 2. Services and call chain

```
O_anim.c (Fett)                    ANIMPLAY=insane (0x62dab0, Pcplay.c)
  Open/Load/Update/Present/Close --> AnimPlay_Open: player (0x70), STREAMER.spooler, 2 TIMER.clocks timers
                                     AnimPlay_Update: streamer pump sizing, AnimPlay_Step (frame pacing)
                                       -> SANM reader 0x0050c869 (state machine, see 3.2)
                                           SHDR -> 0x0050d03c (palette, frame count, SetRate)
                                           FLHD -> ANIMFRAME ParseFlhd -> FLOBDEC SetHeader
                                           FRME -> ANIMFRAME RenderFrame (Frame.c)
                                                     'Bl16' -> FLOBDEC=insane_blocky16 Decode (D_bloc16.c)
                                                                 -> Bitmap_BlitLookup into the render bitmap
                                     AnimPlay_Present -> ANIMFRAME Present -> VIDEO=rogue Blit/PaletteShow
VIDEO=rogue (Pcvidi.c)  Video_BlitLookup: lock HAL frame buffer, hide sprites, convert rows, restore sprites
```

Note: the SANM reader and a few ANIMPLAY entries (0x0050c7f0..0x0050d169: `AnimPlay` reset,
reader, SHDR handler, `IsLoaded`, `Stop`, `Load`, `SetSwapMode`) belong to `Pcplay.c` but the
function map assigns them to `bitmap/Bitmap.c` .

## 3. Container

All chunk headers are `{char tag[4]; u32 size_BE}`; bodies are padded to even length
(the reader rounds `size + 1 & ~1`). Bodies of SANM-level chunks are little-endian.

### 3.1 Layout

| Chunk | Level | Body | Handled by |
|---|---|---|---|
| `SANM` | file | the chunks below | streamer `SetSource(name, 8)` skips the 8-byte header |
| `SHDR` | SANM | 0x426 bytes, table 3.3 | 0x0050d03c |
| `FLHD` | SANM | list of `{tag, size_BE = 8, s16 0, s16 width, s16 height, s16 bitmapType}`, one per codec (`Bl16`) | `AnimFrame_ParseFlhd` -> `Bl16_SetHeader` |
| `ANNO` | SANM | text, skipped | reader |
| `FRME` | SANM | sub-chunks, table 3.4 | `AnimFrame_RenderFrame` |

### 3.2 Reader state machine (0x0050c869)

`AnimPlayer.state` holds either the tag being read or an internal FourCC:
`null` (read the next 8-byte header), `FLHD`, `ANNO`, `SHDR`, `FRME`, `end `, `paws` (swap/pause:
re-present the same frame), `wait`. Any other tag: "Read invalid frame header %c%c%c%c -- CD may
be dirty or damaged." and -2. Return values: 1 frame shown (first 10 frames), 2 loop, 3 swap
(paused), 4 frame shown / end, 5 data not yet streamed, 6 (from AnimPlay_Step) no frame due,
negative = error.

### 3.3 SHDR body

| Offset | Type | Meaning | Real files |
|---|---|---|---|
| 0x00 | u16 | version | 1 |
| 0x02 | u16 | frame count | 30 / 31 |
| 0x04 | s16 x2 | unused | 0 |
| 0x08 | s16 | width | 504 / 640 |
| 0x0a | s16 | height | 375 / 480 |
| 0x0c | s16 | bitmap type | 3 (RGB565) |
| 0x0e | s32 | frame time in us (fps = 1000000 / t, ignored with open flag 8) | 66667 |
| 0x12 | u32 | largest FRME size | |
| 0x16 | u32[256] | palette (copied unless open flag 0x2000; palFlags |= 3) | |
| 0x416 | 16 bytes | unused | |

### 3.4 FRME sub-chunks (`AnimFrame_RenderFrame`)

| Tag | Meaning |
|---|---|
| codec tag (`Bl16`) | `FLOBDEC.Decode(dst, clip, x, y, palette, body, size, flags)`; result bits 1 drew, 2 palette changed, 4 black palette first, 0x80 stop |
| `stor` | the next codec chunk is also copied to the store buffer (codec flag 0x10 needed; Bl16 has 0) |
| `ftch` | decode the stored chunk again |
| `npal` | body: `+0x08 u32 palFlags, +0x0c s16 fadeFrames, +0x0e s16 first (x16 bytes), +0x10 s16 count, +0x14 u32 colours[count]`. fadeFrames 0: set now; else fade toward it over fadeFrames frames |
| `load` | `{s16 id, s16 seq, s16, u32}` + payload appended to the load buffer (`AnimFrame_ReadLoadData`) |
| other | ignored if all 4 bytes are in `'0'..'z'`, else "Bad Header" and 0x8000 |

The internal tags are lower case (`stor`, `ftch`, `npal`, `load`), unlike the usual SMUSH
`STOR/FTCH/NPAL`. The real files contain none of them.

## 4. Frame timing (Pcplay.c)

Times are PIT ticks (1193180 Hz, the TIMER service unit). `targetPeriod = 1193180 / fps`
(15 fps: 79545). Two one-shot TIMER.clocks timers per player:
- frame timer (`AnimPlay_FrameTimerProc`): `framesDue++`, re-armed with `period`;
- sync timer (`AnimPlay_SyncTimerProc`): `syncTicks++` (max 20) after the first frame.

`AnimPlay_Step` returns 6 until a frame is due, then consumes one: `syncTicks--`. When
`syncTicks <= 0` (display ahead) the period grows by target/16 (-1) or target/8 (< -1), max
4/3 target; at 0 it converges to target. When ahead (> 0) the period shrinks by target/16 (1) or
target/8, min 1. While `syncTicks >= 2` the player is "behind" and passes 0x8000 to the frame
(decoders skip non-reference delta frames: Bl16 subcodec 2-4 frames with swap 0).
`AnimPlay_Update` also adapts the streamer pump size, 5..12 x 2 KB per call, to keep the stream
buffer near 60 % full.

## 5. Bl16 (`FLOBDEC=insane_blocky16`, D_bloc16.c)

### 5.1 Chunk body (`Bl16Header`, 0x230 bytes, then data)

| Offset | Type | Meaning |
|---|---|---|
| 0x000 | s16 (+pad) | x (`GetInfo`) |
| 0x004 | s16 (+pad) | y |
| 0x008 | s16 (+pad) | width |
| 0x00c | s16 (+pad) | height (buffers are allocated with height rounded up to 8) |
| 0x010 | s16 | sequence number; 0 = key frame |
| 0x012 | u8 | subcodec |
| 0x013 | u8 | buffer swap after the frame |
| 0x014 | u32 | unused |
| 0x018 | u16[4] | colours of opcodes 0xf9..0xfc |
| 0x020 | u16[2] | key frame background (both delta buffers are filled with it) |
| 0x024 | u32 | decoded byte count (subcodecs 5, 8) |
| 0x028 | u16[256] | colour table (opcodes 0xf7, 0xfd; subcodecs 6-8) |
| 0x228 | s16 | bitmap type of the decoder buffers (0 = default 8); 3 in all files |
| 0x230 | | subcodec data |

### 5.2 Buffers and frame sequence

Three bitmaps (`g_bl16BitmapA/B/C`, created by `Bl16_AllocBuffers` when width, aligned height
or type change). Pixel pointers: `cur` (decode target), `delta1` (previous frame, motion source),
`delta0` (the frame before, opcode 0xf6 source). On `seq == 0` the offset tables are rebuilt
for the width, both delta buffers are filled with the background pixel, and prevSeq = -1.
Subcodecs 2-4 and the swap only run when `seq == prevSeq + 1`.

After decoding `cur` is blitted (`Bitmap_BlitLookup`, or the hook set by `Bl16_Config(1, fn)`)
into the destination bitmap at (x, y) with the clip rect; for 16-bit destinations with another
channel layout a 65536-entry RGB565 lookup is built once (`Bl16_BuildPixelLookup`). Then:
swap 1: `cur <-> delta1`; swap 2: `delta0 <- delta1, delta1 <- cur, cur <- old delta0`.

### 5.3 Subcodecs (`Bl16_Decode`)

| Sub | Meaning | Function | Used |
|---|---|---|---|
| 0 | raw RGB565, width x height | memcpy | yes (key frames) |
| 1 | half resolution RGB565, upscaled with 565 averaging | `Bl16_DecodeHalfRes` | no |
| 2 | 8x8 block codec (5.4) | `Bl16_DecodeBlocks` | yes (most frames) |
| 3 | copy of delta1 (repeat previous frame) | memcpy | yes |
| 4 | copy of delta0 | memcpy | yes (COVER) |
| 5 | byte RLE of the whole frame, `rleSize` bytes | `Polyglot RLE 0x00550b80` | no |
| 6 | one byte per pixel, colour table | loop | no |
| 7 | half resolution, one byte per pixel via colour table, upscaled | `Bl16_DecodeHalfResIndexed` | no |
| 8 | RLE byte stream, one byte per pixel via colour table | loop | no |

RLE (subcodecs 5, 8, PageRes): control byte c, n = (c >> 1) + 1; c & 1: repeat next byte n
times, else copy n literal bytes.

Subcodec use over all 8 files (frames): 0: 9, 2: 224, 3: 5, 4: 4. Swap values: 0: 112,
1: 122, 2: 8.

### 5.4 Block codec (subcodec 2)

The frame is coded as 8x8 blocks, left to right, top to bottom. Each block starts with an opcode
byte. Motion offsets are pixels relative to the block position in `delta1`; `g_bl16MotionVectors`
holds 255 (x, y) pairs (the SMUSH codec 47 table), converted to `y * width + x`.

| Opcode | Bytes (8x8 / 4x4) | 2x2 bytes | Meaning |
|---|---|---|---|
| 0x00-0xf4 | 1 | 1 | copy block from delta1 at motion vector table[op] |
| 0xf5 | 3: s16 offset | 3 | copy block from delta1 at the explicit pixel offset |
| 0xf6 | 1 | 1 | copy block from delta0 (same position) |
| 0xf7 | 4: glyph, c0, c1 | 5: 4 colour indices | 8x8/4x4: glyph filled with colorTable[c0] / colorTable[c1]; 2x2: 4 pixels from colorTable |
| 0xf8 | 6: glyph, u16 p0, u16 p1 | 9: 4 raw u16 pixels | glyph with raw colours; 2x2: raw pixels (row 0, row 1) |
| 0xf9-0xfc | 1 | 1 | fill with paramColors[op - 0xf9] |
| 0xfd | 2: index | 2 | fill with colorTable[index] |
| 0xfe | 3: u16 pixel | 3 | fill with raw pixel |
| 0xff | 1 + 4 sub-blocks | 9: 4 raw pixels | split into 4 sub-blocks (top-left, top-right, bottom-left, bottom-right) of the next level; at 2x2 same as 0xf8 |

Assembler in the original, C in the decompilation: `Bl16_Block8x8` (0x0052e40e), `Bl16_Block4x4` (0x0052e7a3),
`Bl16_Block2x2` (0x0052e967); original registers esi = stream, edi = block, ebp = pitch in bytes.

Opcode counts over all 8 files:

| Level | motion | f5 | f6 | f7 | f8 | f9-fc | fd | fe | ff |
|---|---|---|---|---|---|---|---|---|---|
| 8x8 | 99390 | 1790 | 204812 | 3592 | 493 | 20 | 2976 | 222 | 401461 |
| 4x4 | 677943 | 45299 | 11217 | 409560 | 8861 | 708 | 20216 | 1827 | 430213 |
| 2x2 | 1283983 | 77476 | 19077 | 171673 | 17843 (with 0xff: 0) | 3771 | 107767 | 39262 | 0 |

### 5.5 Glyphs (`Bl16_BuildGlyphTable`)

256 glyphs per size (4 and 8). Glyph `a * 16 + b` is defined by two of 16 edge points
(`g_bl16Glyph{4,8}{X,Y}`):

```
4x4 x: 0 1 2 3 3 3 3 2 1 0 0 0 1 2 2 1     y: 0 0 0 0 1 2 3 3 3 3 2 1 1 1 2 2
8x8 x: 0 2 5 7 7 7 7 7 7 5 2 0 0 0 0 0     y: 0 0 0 0 1 3 4 6 7 7 7 7 6 4 3 1
```

Each point gets an edge class: 0 top (y = 0), 1 bottom (y = n-1), 2 left (x = 0), 3 right
(x = n-1), 4 inside (tested in that order). A line from b to a is drawn with
`len = max(|dx|, |dy|)`, points `p(t) = (a * t + b * (len - t) + len / 2) / len`, t = 0..len
(len 0: point a). Each line point is set, and depending on the classes (ea, eb) the pixels
beyond it too:
1. (2,3), (3,2), (0, not 1), (not 1, 0): column upward to y = 0
2. else (1, not 0), (not 0, 1): column downward
3. else (0,1), (1,0), (3, not 2), (not 2, 3): row to the right
4. else (2, not 3), (not 3, 2): row to the left

Set pixels form list 0 (first colour), the others list 1 (second colour). The tables keep the
cell lists (`(row << log2 n) | col`) and pixel offsets `row * width + col` (`Bl16_BuildOffsetTables`).

## 6. Pixel formats and palette

Decoder buffers and all real files: RGB565 (`BITMAP_RGB565`, type 3). The screen bitmap
`g_videoScreen` (Pcvidi) describes the locked HAL frame buffer (640x480, format from
`hal_LockFrameBuffer`: RGBA or GRAY only, asserted). Conversions go through RGBA rows
(`Bitmap_UnpackToRGBA` / `Bitmap_PackFromRGBA`; 555/565 fast paths in image code). The SHDR
palette and `npal` only matter for indexed bitmaps; `AnimFrame_Present` shows the palette
through `VIDEO.PaletteShow` (no hardware palette in this build: `Video_PaletteApply` is empty).

## 7. Sprites (SPRITE=rogue)

Software overlay sprites (mouse pointer) drawn over the frame buffer by a 30-300 Hz TIMER
callback (`Sprite_TimerProc`). Each of the 10 slots keeps the image, a save-under and a composite
bitmap. Every VIDEO blit/grab calls `Sprite_PreBlit` / `Sprite_PostBlit` / `Sprite_FixGrab` so
sprites are never overwritten or captured.
