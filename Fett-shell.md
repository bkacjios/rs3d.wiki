Sources: `Fett/source/*` (0x4ea9f0..0x507400), `Libs/insane/source/WINDOW/*` (0x5675xx..), image readers and
writers (0x5307c0..0x53dda0). Names are in [`annotations/functions.tsv`](https://github.com/bkacjios/rs3d/blob/main/annotations/functions.tsv), types in [`types/80_fett.h`](https://github.com/bkacjios/rs3d/blob/main/types/80_fett.h)
(DLL mirror: [`src/Fett/source/fett.h`](https://github.com/bkacjios/rs3d/blob/main/src/Fett/source/fett.h)).

## 1. What Fett is

Fett is the shell UI engine ("SWEET" screen objects). A view is a text file (.SLB) listing objects; each
object is an instance of a class (anim, scroll, mapnode, radio, arrow, string/field, text, graphic) and
may carry clami script code. `FettMain_FruteLoop` and `ApplicationRun` drive the frame loop.

## 2. Modules and services

Every class is a LECMODULE (`swe_<name>`) that publishes `SCROBJECT=<name>`, a 19 slot vtable
(`FettScrObjVtbl`). `FettObject_EnumerateClasses` (4ec7e6) collects them into the table at 0x6596f0
(3 words per class: vtable, name, extra). Service pointers filled by LecShare subscriptions:

| address  | service | notes |
|----------|---------|-------|
| 0x708658 | MEMORY  | +0 Alloc(size,file,line), +4 Free |
| 0x708644 | FILE    | +0 open, +4 close, +8 read, +0x28 printf |
| 0x708640 | GUI     | the WINDOW module, see section 7 |
| 0x70865c | SCRIPT  | clami; +0x18 per-object script write |
| 0x708634 | MOUSE   | slot 0 set position, +0xc show, +0x10 hide, +0x14 restore |
| 0x708638 | GAME    | the game's table: Game_StartMission .. SetExplainLine |
| 0x70861c | VIDEO, 0x70860c BITMAP, 0x70864c KEYBOARD, 0x708628 REGISTRY, 0x708608 TIMER, 0x708618 VIRTHERC, 0x708648 POLYGLOT |

## 3. Screen object

`FettObject` common header (0x1b0 bytes): LecNode at +0 (global list head 0x7085f0), class index +8, name
+0xc, rect +0x34, anchors +0x44, colour +0x70, flags +0x98 (bit0 visible, bit2 hidden, bit3 jump to the
linked view on activate, bit4 has code, bit8 disabled), code handle +0x9c, link view +0xa4 (200 bytes),
link target +0x16c (64 bytes), class vtable +0x1ac. Class data follows (arrow 0x1fc total, radio 0x2e0).

Class vtable slots: 0 Describe, 1 Create, 2 Destroy, 3 ReadScript, 4 WriteScript, 8 Refresh, 9 Layout,
10 Draw, 11 EditText, 12 EditProperties, 15 ResizeQuery, 16 MouseEvent(obj,x,y,buttons), 17 SetValue,
18 GetValue. `obj_ObjectSetVal/GetVal` handle messages 0x101 rect, 0x102 flags, 0x103..0x108
colours/params, 0x109 anchors, 0x10a flags; every other message goes to the class slot.

## 4. Frame loop and message flow

`Fett_Initialize` (4ea9f0) -> `Fett_Begin` (4eac08) -> `Fett_Tick` (4eb0ac) -> `Fett_RunFrame` (4eac82).
RunFrame samples mouse/keyboard/joystick into 0x658e2c.., advances the animation clock from the PIT
(1193180 Hz, `FettApi_GetTime` returns 1/100000 s units), calls `FettObject_HandleInput` (4ede73) which
hit-tests objects and calls the class MouseEvent slot, then `FettObject_DrawAll` (4eed39) and flushes
dirty rectangles (`FettDirty_*`, list at 0x6a5f80, 16 bytes each, max 50). A hit object with flag bit3
queues a view change; with bit4 it starts its clami code.

## 5. View history

`Fett_GotoView(view, target, flags)` stores the view file and target in a 10 entry ring (names at
0x658e78, targets at 0x658a50; indices cur 0x60db18, end 0x60db1c, alt 0x60db20, floor 0x65964c) and
sets the pending view (0x658e6c/70/74), which the loop applies at frame start. Flag 2 rewrites the
current entry instead of pushing. ViewForward/ViewBackward/ViewGetPrev/ViewGetNext are the script side.

## 6. View file format (.SLB)

```
SWEETVIEW<TAB>1<TAB>0
<TAB>OBJLIST <count>
<TAB><TAB>OBJECT <name>
<TAB><TAB><TAB><CLASS> <index>       e.g. ANIM 8, GRPH 0
<TAB><TAB><TAB>x y w h
<TAB><TAB><TAB>8 anchor values (4 x,y pairs)
<TAB><TAB><TAB>5 ints (colour/flags group)     "0 8193 0 0 0": second value is the flags word
<TAB><TAB><TAB>2 ints + hex ("0 0 ffffffff")
<TAB><TAB><TAB>hex + int ("ffffffff 0")
<TAB><TAB><TAB>4 ints
<TAB><TAB><TAB>link view / link target / name lines (blank when unused)
CODE <n>                              n lines of clami source (~CODE / ~LINK blocks)
<CLASS BLOCK>                         class text (GRAPHIC: rect, colour, 2 ints, dir line, file name)
```
`FettObject_WriteObjList` (4ed828) is the writer and documents the exact printf formats. Files live in
`SCOUNDREL/DATA/FETT/ROGUE/*.SLB`, with CRLF line endings. Images are TGA/BM/GIF; sounds are .SAD;
animations .SNM.

## 7. Script natives

The clami native table at 0x60b470 (0x18 byte entries, name/function/argc/flags) exposes `ctl_*` (mouse,
joystick, keyboard), `gra_*` (rect, box, line, text), `obj_*` (find/get/set/activate), `sou_*`
(256 slot sound table at 0x6a62c0), `dbs_*` (text database), `str_*`, `reg_*`, `anm_*`, `wor_*`,
`prc_*`, `ViewGoto` etc. Flag 1 means the native receives `ClamiNativeCtx *` first (setting `ctx->yield`
ends the script's turn). All are named after their script name in functions.tsv.

## 8. GUI service (WINDOW)

`GUI=insane` (table 0x63a3d0, 42 slots) is a window object manager (Winobj.c) with dialogs (Getedit.c: file
requester, list chooser, message box, string input; table 0x63a478 = slots 29..40), a progress bar
(getbar.c) and a text editor (Wob_edit.c). Used by Fett's editor-only paths. Slot names marked "guess" in
functions.tsv are from call patterns only.

## 9. Image readers and writers

READANIM, 7 slots: Describe, Open, Close, GetInfo, GetFrame(handle,pixels,palette), ReadImage,
Accepts(name, pass). `Accepts` first checks the extension, then (pass != 0) a magic probe. WRITEANIM has 9 slots.

| module | format | probe |
|--------|--------|-------|
| Readtga | TGA 8/16/24/32 bit | `.tga` |
| Readbm | Jedi Knight "BM  " (0x424d2020 magic, 0x88 byte header) | `.bm` or magic |
| Readgif | GIF87a/89a | magic |
| Readpcx | ZSoft PCX 8 bit | `.pcx` or first byte 0x0a |
| Readflic | Autodesk FLI/FLC (chunks 4, 7, 11, 12, 13, 15, 16) | `.fli`/`.flc` or magic 0xAF11/0xAF12 |
| Readilbm | EA IFF ILBM/PBM (BMHD, CMAP) | `.lbm` or FORM..ILBM |
| Readauto | dispatcher via READANIM.chainto | never by name |
| Writtga, Writauto | TGA writer, writer dispatcher | |

## 10. Funcmap corrections

- "Writtga.c" 005307c0..005340d0 is the bitmap draw/convert library (Bitmap_*), not a writer.
- "Winobj.c" 00568020/110/130 are Math_Asin/Acos/Atan2 and 00568270 is Mtx44_Perspective.
- "Dirty.c" also holds the sound slot table (503320..5035d2) and GAME thunks (503610..5036bf).
- "Readauto.c" 0053cec0..0053dda0 is IJG libjpeg (vendor, unnamed).
