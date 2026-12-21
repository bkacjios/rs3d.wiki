Source files (paths from the funcmap; `?` dropped): `Libs/insane/source/lecshare/lecshare.c`,
`memory/memory.c`, `timer/timer.c`, `registry/registry.c`, `TEXT/Text.c`, `resource/Polyglot.c`,
`RESOURCE/Resource.c`, `RESOURCE/Image.c` (the IMAGEBANK module), `bitmap/Bitmap.c`.
Types: `decomp/types/70_lecshare.h` (LecShare, lists, MEMORY/FILIO tables) and
`decomp/types/75_core.h` (the rest). Reconstructed source: `decomp/src/Libs/insane/source/*/`.

The funcmap boundaries are a little off. What the code shows:

| Range | Funcmap file | Real content |
|---|---|---|
| 0050b6a9 | lecshare.c | `Bitmap_GetPixel`, called by Pageres |
| 0050c7f0..0050d169 | lecshare.c / Bitmap.c | tail of `ANIMATE/Pcplay.c` (ANIMPLAY slots 6..9 and the SMUSH chunk state machine) |
| 005506d0..005509c2, 00550a30, 00550b60..00550ce0 | memory.c / Polyglot.c | small utilities: memcpy/memset helpers, rectangles, error ring, random, RLE decoder |
| 00552720..00552895 | timer.c | registry read/write functions |
| 00552cd7..005531b1 | Text.c | timer functions |

## 1. LecShare: the interface registry

LecShare is a flat table of named interface tables (`g_lecEntries[0x200]` at 0x6b3004, 12-byte
`LecShareEntry {name, table, refCount}`, count at 0x6b3000). The host table `g_lecShareHost` (0x632950)
is the only thing a module gets:

| Slot | Function | Notes |
|---|---|---|
| +0x00 | `LecShare_Publish(name, table)` 0050bb16 | Strips blanks from `name` **in place** (the literals live in writable .data). Reuses the last free entry, else appends. No duplicate check. 1 when full |
| +0x04 | `LecShare_Unpublish(name)` 0050bbde | Clears the last entry with that name (case-insensitive). Returns its refcount, 1 if not found |
| +0x08 | `LecShare_Acquire(name, cfg)` 0050bc78 | See below. refcount++ |
| +0x0c | `LecShare_Release(table)` 0050bdbd | refcount-- of the last entry with that table pointer |
| +0x10 | `LecShare_BatchSubscribe(list, cfg)` 0050be26 | |
| +0x14 | `LecShare_BatchUnsubscribe(list)` 0050bf15 | |
| +0x18 | `LecShare_Enumerate(class, index)` 0050bfb8 | index-th name of a class (class 0 = all). Caches position, index and class so a loop 0,1,2... is linear |
| +0x1c | `LecShare_Count(class)` 0050c1b2 | (named `Exists` in the header) |
| +0x20 | `Error(fmt, ...)` | default `LecShare_DefaultError` (no-op); LecShare_Initialize stores the caller's hook here |

### Name syntax

A published name is `CLASS=impl` (`LECMODULE=insane_timer`, `TIMER=insane`, `FILIO=insane_bundle`).
A requested name is `CLASS` or `CLASS.qualifier` (`MEMORY.workspace`, `FILIO.chainto`, `TIMER.app`).
The qualifier names the use site so that a config string can route one use to another implementation.
Class comparison (`LecShare_ClassLength` + `LecShare_StrNICmp`) is case-insensitive and stops at `.`/`=`.

A config string is a list of `KEY=value` items separated by blanks, `,` or `;`. Keys are `CLASS` or
`CLASS.qualifier`. `LecShare_ConfigLookup(name, cfg)` (0050c2af) copies the string into
`g_lecCfgBuf` and returns the value for `name`: an exact key wins at once; a bare `CLASS` key matches a
qualified name as a fallback and the scan goes on for an exact one.

### Acquire resolution order

`LecShare_Acquire(name, cfg)` returns 0 before `g_lecReady` (set at the end of LecShare_Initialize).
The implementation is the first hit of:

1. `g_lecOverrideCfg` (4th argument of LecShare_Initialize; the game puts its VIDEO/MOUSE/... choices here),
2. `cfg` (the caller's own string, usually the `param` its register function received),
3. `g_lecDefaultCfg` (3rd argument; game: `"READANIM=insane_auto"`),
4. none of them: if any `CLASS=*` is published, the first one (`Enumerate(CLASS, 0)`); else 0.

Then `CLASS=impl` must exist exactly (case-insensitive) or the result is 0.

### BatchSubscribe

`LecSubscription {void **out; const char *name; const char *impl;}`, terminated by `out == 0`.
For each entry: Acquire(name, impl) when impl is non-empty, then Acquire(name, cfg) when cfg is
non-empty, then Acquire(name, 0). The first failure prints
`LecShare:BatchSubscribe Couldn't subscribe to %s interface.` and returns 1 (already acquired entries
stay acquired). BatchUnsubscribe releases in reverse order and zeroes `*out`.

### Module life cycle

Every module has `X_Register(host, param)` that publishes `LECMODULE=name` = `LecModule {reg,
Unregister, Startup, Shutdown}` plus its service tables. Order in `main` (004ea42c; 004ea726 is the
same with a different exit path):

1. Build the override config in 0x658848: `"VIDEO=rogue MOUSE=rogue KEYBOARD=rogue JOYSTICK=rogue MEMORY=rogue "`
   (each `=insane` instead when its flag at 0x658830..0x658840 is 0; 004dbf00 sets them all to 1).
2. `LecShare_Initialize(Insane_ErrorPrintf, list@0x60d450, "READANIM=insane_auto", cfg)` 0050b720:
   resets the state, calls every register function, sets `g_lecReady`.
3. Module configuration through their Config functions (command line `/l<file>` = Bundle lookup log,
   `/v<hex>` = video mode; `Zfilio_Config(1, ".znm")`; `Registry_Config(...)` (section 4);
   `Bundle_Config(2, "\scoundrel\data\fett\", 4, diskSwap)`; game constants appended (004ea2f0) and
   `Script_Config(1, 200, 2, 0x23, 3, natives@0x60b470, 4, constants)`).
4. `host->BatchSubscribe(list@0x60d320, 0)`; failure prints "Application Subscription failed".
5. `LecShare_Startup` 0050b840: `Startup()` of every LECMODULE in publish order; the first nonzero
   result prints `LecShare_Startup: Failed with module %s.`, shuts the started ones down and fails.
6. `GAME->Run(argc, argv)` (table `GAME=game`, slot +0x20).
7. `LecShare_Shutdown` 0050b93d: `Shutdown()` from the last started module back to the first.
8. `BatchUnsubscribe`, `LecShare_UnregisterAll` 0050b79c (`Unregister()` last published first).
9. Every message still in the error ring (`Insane_PopError(0)`) is printed.

Modules acquire their own services in `Startup` (they are all published by then) and release them in
`Shutdown`. `LecShare_LoadLibrary/LoadLibraries` (0050ba0e/0050ba82) can load a DLL and call an
exported register function; the game does not use them.

### Register list (0x60d450, `LecRegisterEntry {reg, param}`), in publish order

| # | Register | Published | param |
|---|---|---|---|
| 1 | 005501c0 Memory_Register | LECMODULE=insane_memory, MEMORY=insane, MEMORY=insane_debug | |
| 2 | 0050d1d0 Bitmap_Register | LECMODULE=insane_bitmap, BITMAP=insane | |
| 3 | 005528d0 Timer_Register | LECMODULE=insane_timer, TIMER=insane | |
| 4 | 00552420 Registry_Register | LECMODULE=insane_registry, REGISTRY=insane | |
| 5 | 004e7640 | LECMODULE=rogue_video, VIDEO=rogue, SPRITE=rogue | |
| 6 | 004ea020 | LECMODULE=rogue_memory, MEMORY=rogue, MEMORY=rogue_debug | |
| 7 | 004e93b0 | LECMODULE=rogue_mouse, MOUSE=rogue | |
| 8 | 004e8920 | LECMODULE=rogue_keyboard, KEYBOARD=rogue | |
| 9 | 004e8350 | LECMODULE=rogue_joystick, JOYSTICK=rogue | |
| 10 | 00520b50 | LECMODULE=insane_directory, DIRECTORY=insane_directory | "FILIO=insane_bundle" |
| 11 | 00520a20 | LECMODULE=insane_stdio, FILIO=insane_stdio | |
| 12 | 0051fbe0 Cache | LECMODULE/DEBUG/FILIO=insane_cache | "FILIO=insane_bundle" |
| 13 | 0051e6d8 Bundle | LECMODULE/DEBUG/FILIO=insane_bundle | "FILIO=insane_stdio" |
| 14 | 0051e020 Zfilio | LECMODULE=insane_zfilio, FILIO=insane_zfilio | "FILIO=insane_bundle" |
| 15 | 0051d5f0 Streamer | LECMODULE=insane_streamer, STREAMER=insane_streamer | "FILIO=insane_zfilio" |
| 16 | 0051d2a0 StdFile | LECMODULE=insane_stdfile, FILE=insane_stdfile | "FILIO=insane_cache" |
| 17 | 005532f0 Text_Register | LECMODULE=insane_text, TEXT=insane | "ANIMRES=swe_link_text" |
| 18 | 005515d0 ImageBank_Register | LECMODULE=insane_imagebank, IMAGEBANK=insane | |
| 19-26 | 0053c9a0 0053bb00 0053a570 00539d80 005392f0 005381f0 005374b0 00536d90 | READANIM=insane_auto, _ilbm, _flic, _pcx, _gif, _bm, _tga, _jpeg (each with LECMODULE=insane_readX) | |
| 27-28 | 00536830 00536070 | WRITEANIM=insane_auto, WRITEANIM=insane_tga | |
| 29 | 005513a0 Resource_Register | LECMODULE=insane_resource, RESOURCE=insane | |
| 30 | 0050ab10 | LECMODULE=insane_pageres, ANIMRES=insane_page | |
| 31 | 00556710 | LECMODULE=insane_gui, GUI=insane, DIALOG=insane | |
| 32 | 00509c60 | LECMODULE=insane_animplay, ANIMPLAY=insane, DEBUG=insane_animplay | |
| 33 | 00508d40 | LECMODULE=insane_animframe, ANIMFRAME=insane, DEBUG=animframe | |
| 34 | 0052c5a0 | LECMODULE=insane_blocky16_flobdec, FLOBDEC=insane_blocky16 | |
| 35 | 00511800 | LECMODULE=insane_clami_symtable, SYMTABLE=insane_clami | |
| 36 | 0050db50 | LECMODULE=insane_clami_script, SCRIPT=insane_clami, DEBUG=insane_clami_debug | |
| 37 | 005b87d0 | LECMODULE=insane_virtherc, VIRTHERC=insane | |
| 38 | 004dc980 | LECMODULE=game, GAME=game | |
| 39 | 00550d40 Polyglot_Register | LECMODULE=insane_polyglot, POLYGLOT=insane_polyglot | |
| 40 | 00502ee0 | LECMODULE=swe_dirtyrect, DEBUG=swe_dirtyrect_debug | |
| 41-48 | 004ff1f0 004fc5e0 004fbfd0 004fae40 004f9bb0 004f5bb0 004f3ac0 004f2c20 | SCROBJECT=graphic, text, string, arrow, radio, mapnode_node + mapnode_map, scroll, anim (each LECMODULE=swe_X) | |
| 49 | 004ec790 | LECMODULE=swe_object | |
| 50 | 004f26b0 | LECMODULE=swe_debug | |
| 51 | 004f1370 | LECMODULE=swe_link, ANIMRES=swe_link_text, DEBUG=swe_link_debug | |

The task brief's "register list at 0x60d4a0" is the middle of this list (entry 11 onwards).
Note `LECMODULE=insane_registry`'s `reg` slot points at `Timer_Register` (copy/paste slip in the
original; nothing calls through that slot).

### Application subscriptions (0x60d320, `LecSubscription`)

| out | name | impl |
|---|---|---|
| 0x708658 | MEMORY.app | |
| 0x708608 | TIMER.app | |
| 0x708628 | REGISTRY.app | |
| 0x708634 | MOUSE.app | |
| 0x70863c | FILIO.app | FILIO=insane_stdio |
| 0x708644 | FILE.app | |
| 0x708604 | DIRECTORY.app | |
| 0x70864c | KEYBOARD.app | |
| 0x70861c | VIDEO.app | |
| 0x70860c | BITMAP.app | |
| 0x70862c | TEXT.app | |
| 0x708640 | GUI.app | |
| 0x708624 | READANIM.app | |
| 0x708650 | WRITEANIM.app | |
| 0x708660 | RESOURCE.app | |
| 0x708664 | ANIMRES.app | ANIMRES=insane_page |
| 0x708620 | IMAGEBANK.app | |
| 0x708610 | ANIMPLAY.app | |
| 0x708630 | SYMTABLE.app | |
| 0x70865c | SCRIPT.app | |
| 0x708618 | VIRTHERC.app | |
| 0x708654 | JOYSTICK.app | |
| 0x708638 | GAME.app | |
| 0x708648 | POLYGLOT.app | |

With the override config, VIDEO/MOUSE/KEYBOARD/JOYSTICK/MEMORY resolve to the `rogue` versions;
classes with one implementation resolve through step 4; READANIM resolves to `insane_auto` (default config).

### Qualified names acquired by modules (from the strings and their users)

`MEMORY.workspace` (almost every module), `MEMORY.buffers` (bundle/cache/zfilio), `FILE.io`,
`FILIO.chainto`, `FILIO.io`, `BITMAP.storage/.workspace/.work/.buffers/.clear/.setimage`,
`VIDEO.getbm/.display/.getbounds`, `ANIMRES.renderer` (Text), `RESOURCE.foreignfont` (Text),
`READANIM.images/.chainto`, `WRITEANIM.chainto`, `TIMER.clocks/.delays/.sprite_thread`,
`ANIMFRAME.render`, `SOUND.lipsync`, `STREAMER.spooler`, `SYMTABLE.variables`, `FLOBDEC.temp`,
`KEYBOARD.input`, `MOUSE.input`, `DIRECTORY.find`, `TEXT.labels`, `SPRITE.pointer`,
`VIRTHERC.debug`, `VIRTHERC.dump_rects`. No `SOUND=` is published, so `SOUND.lipsync` resolves to 0.

### Game constant list (0x60c0b8 via 004ea2f0)

Not LecShare: 004ea2f0 appends a 0-terminated `{name, value}` list to the script constant table
`0x658844`, which goes to `Script_Config` tag 4. The 88 constants at 0x60c0b8 are TRUE/FALSE,
COL_white..COL_black (0xffRRGGBB-like values), SEEK_*, VIEWGOTO_FLAG_*, OBJECT_/TEXT_/FIELD_/GRAPHIC_/
SCROLL_/ANIM_ SETVAL/GETVAL selectors, KEY_* and JOY_* bit masks.

### Error hook

The game passes `Insane_ErrorPrintf` (00550950): vsprintf into a ring of 20 x 200 chars
(`g_errorRing`, head `g_errorHead`, count `g_errorCount` capped at 19). `Insane_PopError(all)` returns
the oldest message. main prints them all after shutdown.

## 2. Memory

`MEMORY=insane` = `{malloc, free, realloc}` of the CRT (the file/line arguments are ignored).
`MEMORY=insane_debug` = `{MemDebug_Alloc, MemDebug_Free, MemDebug_Realloc}`: each block is
`[u32 size][user data][u32 guard = block address]`; every operation logs
`"%16s line %4d: %s %8ld @ %08lx (%ld)"` (Alloc, Free, Re-Free, Re-Alloc, Re-UnAlloc) and keeps a
`MemTrackNode` per block. A bad guard is reported as `OVERWRITTEN!`; a second free as an error.
At Unregister it prints `Maximum Usage` and a Request Summary (Unfreed / Freed / Freed Twice per
block). The game routes MEMORY to `MEMORY=rogue` (004ea020) instead.

LecList helpers (Amiga style, see 70_lecshare.h): `List_Init` 00550a90,
`List_Insert(node, ref, before)` 00550abd (before = 0: after ref, so `ref = list` puts it at the head;
before != 0: before ref, so `ref = &list->last` (the tail sentinel at list+8) puts it at the tail),
`List_Remove` 00550b29.

Other helpers here: `Rect_Union/Intersect/Contains`, `Mem_Copy/Mem_Set` (asm `rep movs/stos`),
`Insane_Random(range)` (LCG `x = x*0x1502f8a3 + 0x335570f`, result `((x>>3)&0xffff)*range>>16`,
seeded once from a code address plus stack garbage), and the RLE decoder used by IMAGEBANK and
others: control byte `c`, count `(c>>1)+1`, `c&1` = repeat the next byte, else copy literal bytes.

## 3. Timer

One high-priority thread (`Timer_ThreadProc`) wakes every <= 10 ms and runs `Timer_Tick` under a
mutex once per 16 ms of `timeGetTime`. Time unit = PIT tick (1193180 Hz); each tick adds
`g_timerTickIncrement` = 0x4dae (1193180/60) to `g_timerTime`. The configured rate (300 Hz,
`Timer_Config` tag 1) only feeds `Timer_Start`'s first argument, which is overwritten with 0x4dae.

19 timers (`TimerSlot` 0x20 bytes, ids 1..19). `Timer_Add(fn, period, flags, user)`; callbacks get
`(id, user)` and run while `accum >= period` (catch-up), `accum -= period`. Flags: 1 async
(first pass, from the thread), 2 one-shot (period cleared), 4 deferred (`Timer_RunDeferred`, through
the setjmp/longjmp wrapper `Timer_DispatchDeferred`), 0 = synchronous second pass guarded by `busy`,
8 = `Timer_Resync(elapsed)` folds `elapsed - sinceResync` into the accumulator.
`Timer_Suspend/Resume` nest a SuspendThread counter; ticks while suspended only advance the time.

## 4. Registry

Values live under `HKEY_LOCAL_MACHINE\<root>\<company>\<product>\<version>`. Defaults:
`Software\LucasArts Entertainment Company\Generic Product\<empty>`. The game calls
`Registry_Config(2, "software", 3, "LucasArts Entertainment Company LLC", 1, "Rogue Squadron", 4, "v1.0", 0)`,
so the key is `HKLM\software\LucasArts Entertainment Company LLC\Rogue Squadron\v1.0`.

Reads open each level with KEY_READ (0x20019); writes create the path with KEY_ALL_ACCESS and always
store type REG_DWORD (4), even for strings and blobs (quirk). Values the game reads:
`Source Dir` and `CD Path` (strings, 80 bytes, 004ec466 CD check: "CDERR: No CD PATH key in
registry."). The script natives `reg_RegistrySetEntry/ReadValue/WriteValue/ReadData/WriteData/
ReadString/WriteString` (00503a79..00503aff) expose the whole table, but no shipped script calls them.

## 5. Text and fonts

A font is any ANIMRES resource opened through `ANIMRES.renderer` (Text's register param routes it to
`ANIMRES=swe_link_text`): frame N is the glyph of character N, frame width = advance, line height =
height of frame 'y' (else 'H', else ' ', else 4). The front-end fonts are `.BM` files in
`BUNDLE.000\SCOUNDREL\DATA\FETT\GENERAL\FONTS` (ARIAL10, ARIAL14, COURIE14, INDU20..INDU72), read by
`READANIM=insane_bm` (not this part). A font set is a circular list of up to N fonts opened by
`Text_OpenFontSet(&set, N, name0, name1, ...)`; set 0/-1 means `g_textDefaultFontSet`.

String markup (unless flag 0x80 raw):

| Sequence | Meaning |
|---|---|
| `^^` | literal `^` |
| `^fNN` | switch to font NN of the set (2 decimal digits; 00 = primary) |
| `^cNNN` | color = palette index NNN (3 decimal digits; > 255 = the default color) |
| `^rRRGGBBAA` | color = 8 hex digits, stored byte-swapped (0xAABBGGRR) |
| `^l` | the next byte is a single-byte character even if it is a double-byte lead byte |
| `\n` | new line; `\t` next multiple of 20 px (`g_textTabWidth`); `\r` and 0xfe ignored |

Checked against the data: `ROGUELOGIN.SLB` uses `"^rff0000ff|^rffaf00ff"` for its field cursor.

`Text_DrawString(set, bm, clip, x, y, color, bg, flags, bounds, s)` flags: 1 center on x, 2 right
align on x, 4 word wrap to `bounds` width (lines broken at spaces / 0xfe, max 1500 lines),
0x10 background box (DrawChar), 0x40 center vertically on y, 0x80 raw. Returns the y below the text.
Without a font, an internal 4x5 1-bpp font (`g_textBuiltinFont`, 6 px per line) draws into 8-bit
bitmaps. An optional double-byte "foreign" font (`Text_Config` tag 1, loaded with
`RESOURCE.foreignfont`; type 0 16x16, 1 size from header bytes 2/3, 2 17x15) handles lead bytes;
the game never configures it.

## 6. Polyglot (multi-language strings)

UI strings may be written `"/KEY/default text"`. `Polyglot_Translate(table, s)`:
- no leading `/`: returned unchanged;
- no table, or mode 2, or table without data: the default (text after the second `/`);
- mode 1: `s` unchanged;
- else KEY (max 99 chars, upper-cased) is binary-searched in the table; found: its text, or the
  whole `s` when the text is empty; not found: the default.

File format (`Polyglot_Load`): whole file; if the first 4 bytes are `RCNE` the rest is XOR 0xdd.
Lines end with CR LF (split at CR, skip 2). Each line `KEY<TAB>text`; key upper-cased; VT (0x0b) in
the text becomes `\n`. Keys sorted with strcmp.

The game loads `.\language.tab` into the default table at start (004ea9f0) and translates the
disk-swap prompt and SWE text objects with slot 2. Check against the real files: no
`language.tab` is shipped in any bundle or on the CD (English release), and no front-end
`.SLB`/`.S` string starts with `/`, so Polyglot is a pass-through in this version.

## 7. Resource, ImageBank, Bitmap

`RESOURCE=insane`: `Resource_Load(&buf, &size, name)` reads a whole file (FILE.io) into a
MEMORY.workspace block (-0x67 open failed, -0x65 no memory); `Resource_Free(&buf)`.

`BITMAP=insane`: `Bitmap_Create(&bm, w, h, type)` allocates one block (8-byte prefix, 0x54-byte
`InsaneBitmap`, pixels, plus 256 dwords for type 1). Types: 0 I8, 1 I8 + palette, 2/7 RGB/BGR555,
3/8 RGB/BGR565, 4/9 RGB/BGR888, 5/10 ARGB/ABGR1555, 6/11/12 32-bit variants, -1 = screen format
from `VIDEO.getbm`. The header carries per-channel bits, shifts and loss. Quirk: type 1 points the
palette at the pixel buffer (`bits`), not after it.

`IMAGEBANK=insane`: a bank stores many same-type images packed (RLE, or raw when bank flag 1) and
keeps `slots` unpacked `InsaneBitmap`s as an LRU cache. `ImageBank_Lock(bank, i, flags)` returns a
bitmap for image i (flag 1: unpack its pixels, 2: mark dirty so eviction packs it back,
4: keep).
