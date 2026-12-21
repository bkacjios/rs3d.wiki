This source is the 1.2 code. `-DRE_V10=ON` builds the code of 1.0 instead where the two differ, and `-DRE_GOG=ON` adds the
two small patches of the later releases (GOG, Steam), which are otherwise the 1.2 build.

| release | EXE | sha256 | `DATA.DAT` |
|---|---|---|---|
| 1.0, first CD (mastered 1998-11-15) | 2,415,616 bytes, PE timestamp 1998-11-14 | `3b42f9ec...` | 31,577,904 bytes |
| update 1.0.1 | not available to us | - | - |
| update 1.2 (`rogueupd12.exe`) | PE timestamp 1999-06-28, "Version 1.000 (US_Build 59)" | `90c94640...` | 31,762,480 bytes |
| the CD used here (a later pressing, mastered 1999-09-22, volume `ROGUE_1_000`; its readme says version 1.3) | the same file as update 1.2 | `90c94640...` | 31,670,192 bytes |
| GOG (`setup_sw_rogue_squadron3d_2.0.0.3.exe`, labelled 1.3) | 1.2 + two patches | `07647096...` | the same file as that CD |
| Steam | GOG EXE wrapped in SteamStub | `6ca7ddac...` | not checked |

The 1.2 update and the "1.3" CD hold the same EXE, and that EXE still calls itself "Version 1.000", so use the hash to
tell versions apart. A file called
`rogueupd121.exe` is the same file as `rogueupd12.exe`, not a 1.2.1.

## Telling the CDs apart

Both are labelled `ROGUE_1_000`. Hashes of the English discs, from [Redump](http://redump.org/) (raw 2352-byte sectors) and
for the 2048-byte ISO images:

| disc | Redump | raw image SHA-1 | ISO size | ISO SHA-1 |
|---|---|---|---|---|
| 1.0 (1998-11-15) | [9411](http://redump.org/disc/9411/) | `f3fcc7dc144e12724d74a9ed52a5bf34788f34ba` | 85,391,360 | `7782a7fcff613331038ccb6ca32bdf8f92cf92ec` |
| the CD used here (1999-09-22) | [107404](http://redump.org/disc/107404/) | `d91a1ff28caf269129d6034f2a19b663b1a5bce3` | 86,286,336 | `3a353948e8dae60555e11ea15391ea3942faf250` |

## 1.0 -> 1.2

Found by comparing the two EXEs function by function with addresses masked, then reading the differences. Of about 5,000
functions, some 4,800 are the same; about 110 of the others differ only in assert line numbers, register choice or
compiler output. Nothing was run. Names are those of this source.

**Naboo Starfighter** (internal name `koelsch`)

- The ship's own code ([`src/craft/naboo.c`](https://github.com/bkacjios/rs3d/blob/main/src/craft/naboo.c)) is already in 1.0 and is the same there. 1.0 cannot load it:
  `AddCraft_LoadKoelsch` is an empty function that returns 0, called from `Cheat_Apply` for cheat flag 0x10, and the
  model is not on the disc. 1.2 implements the function and calls it for the hangar (`Frontend_Run`) instead.
- Its model and textures are the new resource group `data2`, registered by the front end, missions, cutscenes and
  shell. `Model_LoadPackage` takes `koelsch`/`kolsch` files from it.
- Unlock: `Level_GetCraftMask` adds craft bit 0x100 once the player is past the level; `Level_GetCraftMaskBasic` where the
  X-wing is available. Levels 3, 6, 8, 0xB, 0x10 and 0x12 (counted from 0) do not allow it.
- Craft type 8 was added to the per-craft switches: shields, damage and its speech, altitude limit, flight, trails.
- New effects: chrome reflection (`Glow_MapChrome`) and its own missile trail (`Missile_Handler`).
- It has a cockpit (`c_kolsch`, also in `data2`) and a cockpit view like the other craft. Only the change to some outside
  views differs: `Camera_Control` (action 6) and `Camera_RestoreMode` switch at once instead of blending.

**Graphics**

- `hal_BlitI4ToAI88` got flag 8, "write two bytes per pixel", and `d3dtex_ConvertImage` passes it. In 1.0 4-bit textures
  were written at one byte per pixel into a 16-bit AI88 surface on cards that have that format. This is probably the
  Voodoo 3 / Banshee corruption fix; nothing in the code names those cards.
- `Frontend_ApplyScreenMode` can switch hardware 3D off for the shell and menus, depending on the driver and a setting.
  1.0 always had it on.

**Languages**

- Key and button names and help texts are no longer fixed English: key names are looked up in the text table (`/DIK_...`),
  the mission result picture is chosen by `\LANGID` (de, fr, sp, it), and the launcher scripts moved to `*_P.slb` files in
  the new `BUNDLE.002`.

**Data tables**

The tables in `.rdata` and `.data` were aligned and compared too. No existing gameplay number changed: craft, weapons,
enemies and levels have the values they had. What is new there is for craft type 8 (its handler pointer, speeds, camera
limits, engine sound), whose entries are zero or absent in 1.0, so 1.0 has the handler's code but nothing that points to
it. The other changes are texts, file names and the DirectX library's own constants.

**Smaller changes**

- `Save_StoreCurrent` uses the Windows date and time formats instead of the C library's.
- `FettText_GetValue` knows one more kind of value, and `TextTable_Load` returns 0 instead of 1 on one path.
- `Bridge_Update` draws the craft icons of a level at another moment: 1.0 when the new level slides in, 1.2 when the old one
  has gone and again when the level is picked. `Bridge_SetBriefingText` was rewritten but gives the same text.
- `Ending_Run`: 1.0 starts the ending's song again when it has finished.
- `Settings_ResetDefaults` and `Shell_InitFettDefaults` no longer change a setting on 200 MHz machines with a Glide card;
  the test is now `Shell_IsFastMachine`.
- `Intro_Run` no longer loads a Nintendo 64 Controller Pak model (`frontend/mempak`), and `Title_Run` no longer loads the
  helmet, controller and rebel logo models of the N64 title screen. The models are still in the data, and 1.2 still has
  the code that draws them, with pointers that nothing sets.
- The 1.2 EXE was linked without unused functions (the text of 1.0 is 30 KB larger) and with a relocation table.

**Not changed:** the CD check and `d3d_LockFrameBuffer`, so the menu crash after a won mission is in 1.0 too, and the cheat
code table.

### The `RE_V10` build

It has all the code changes above, in the functions named there. What stays as in 1.2, because it belongs to the 1.2 EXE's
data or to the files of your installation:

- texts looked up through the text table (key names, help texts), and the launcher scripts (`*_P.slb`);
- `FettText_GetValue` keeps its extra value, in case those launcher scripts use it;
- `Wingman_Handler` adds 9 to the craft type for the engine sound, not 8: the sound table of 1.2 has one more player craft;
- the table entries for craft type 8, which nothing reaches: 1.0 always removes the ship from the hangar (`Hangar_Init`);
- functions that only 1.2 has (`Glow_MapChrome`) stay in the build but are not used;
- assert line numbers, and code that differs without a visible effect.

From the later CD's readme: the Naboo is available after winning a level with that level's default craft; works with the
Voodoo 3, and with the Matrox G400 from driver 5.21.

## `DATA.DAT`: update 1.2 against the later CD

No difference in content. The update's file is the CD's file with its last 92,288 bytes, the resource group `data2`,
a second time at the end. `DATA.HDR` is the same and points to the first copy, so the second one is never used. The
1.0 file is exactly that much shorter than the CD's, and its `DATA.HDR` has two entries instead of three, so the updater
probably appends `data2` to a 1.0 file without checking whether it is already there.

## 1.2 -> GOG

Eight bytes of the EXE in two places. The data files are those of the later CD. Both are in `RE_GOG`; the second one is also in
`RE_FIXES`.

| function | address (file offset) | 1.2 | GOG | effect |
|---|---|---|---|---|
| `CD_VerifyDisc` ([`src/pc/cd_verify.c`](https://github.com/bkacjios/rs3d/blob/main/src/pc/cd_verify.c)) | 0x4EC47E (0xEB87E) | `mov al,[0x60DB0C]` | `mov [0x60DB0C],al` | `eax` stays 0: the CD check is skipped |
| `d3d_LockFrameBuffer` ([`src/dx_glue/d3d.c`](https://github.com/bkacjios/rs3d/blob/main/src/dx_glue/d3d.c)) | 0x57C489 (0x17B889) | `movsx eax,word [0x73A50C]` | `mov eax,0; nop; nop` | no row offset in the locked frame buffer |

The second one is a real bug fix. The menus draw all 480 rows, so with the offset they write up to 70 rows past the end of
the surface when they come back after a won mission. That damages the heap and can crash the game.

## GOG -> Steam

`.rdata`, `.data`, `.rsrc` and `.reloc` are identical. `.text` is encrypted on disk and decrypted at start by SteamStub
(section `.bind`), after the DLLs are loaded. The hook DLL therefore waits until 0x401000 holds the expected code before it
installs the hooks ([`src/re/dllmain.c`](https://github.com/bkacjios/rs3d/blob/main/src/re/dllmain.c)).

## Which EXE the builds accept

- Hook DLL: any of the four (PE timestamp 0x3777F753).
- Standalone EXE: any of them as the source of the data; the result is the same.
