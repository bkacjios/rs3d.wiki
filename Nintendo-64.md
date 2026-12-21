Read from the US ROM (`Rogue Squadron`, game code `NRSE`, 16 MiB, big-endian `.z64`). Offsets are ROM file offsets. Nothing
here was tried on a console or in an emulator; "published" means that code lists on the web give the code.

## Resource archive

Same resource manager as the PC's `DATA.HDR`/`DATA.DAT` ([Archive formats](Archive-formats), section 2), but big-endian and compressed.

- Directory: 32-byte nodes from 0xfeffe8 (`box_HOB`). `u32 offset`, `u32 size`, `u32 packedSize`, `u32 flags`, `char name[16]`.
- Data of a node: 0x144380 + `offset`, also for the nodes inside a group.
- Flag 0x00010000: the data is a zlib stream of `packedSize` bytes. `packedSize` 0xffffffff: not compressed.
- Flag 0x80000000: group; the low bits give the size of its part of the directory (`pl_crafts`: 0x6a0).

`*_HOB` (models) and `*_HMT` (materials, textures) have the PC layout with big-endian fields. Byte data (names, palettes,
8-bit and 4-bit texels, vertex colours) is the same in both.

## Passcodes

Eight letters from a 29-character wheel instead of the PC's ten: see [Passcodes](Passcodes), which lists both
versions side by side and how the N64 codes were found.

## Naboo Starfighter cockpit

The ship is called `koelsch` in the data, its cockpit `c_kolsch` (`c_kolsch_HOB`, 17860 bytes; `c_kolsch_HMT`, 24528 bytes).

- One model with one node, 210 polygons (356 triangles), 16 materials, 13 textures (`c_nsf_*`). Y points down, Z forward.
- **PC 1.2 has the same cockpit** in resource group `data2`: all polygons (positions, texture coordinates, colours,
  materials) and all decoded textures are identical. No N64 data is needed to use it.
- PC 1.2 also has its values in the cockpit tables ([`src/craft/cockpit_view.h`](https://github.com/bkacjios/rs3d/blob/main/src/craft/cockpit_view.h)), entry 8: eye offset (0, 6.51, 8.8), scale
  1/17, near plane 0.1171875, far plane 35.15625. `GameLoop_CreatePlayerCraft` loads the model.
- Nothing in the code blocks the cockpit view: entry 0 of the ship's camera table (0x5f7450) is the cockpit camera (mode 3),
  as for the X-wing. Read from the code, not tried in the game.

## The `RE_N64` build

`-DRE_N64=ON` builds the game code of the N64 release (USA 1.0, ROM SHA-1 `ed42eed1ee2db646ff7ef94ba8c5421d164a4f0d`)
wherever it differs from the PC's. It is a standalone EXE like any other: the PC's data, renderer, sound, input and
saves stay. So it shows how the two versions *play* differently, not how they look or sound. A ROM build is not possible:
the N64's graphics, audio and memory code is not part of this source.

Each difference is an `#ifdef RE_N64` block in the PC function, with the address of the N64 function in a comment.

### How the two are compared

The N64 code is MIPS, the PC's x86, so nothing can be compared byte for byte. N64 functions are paired with PC functions:

1. first by the strings both use (file names, model and texture names: about 140 pairs),
2. then through the call graph: an N64 function is paired with the PC function that its already-paired callers and callees
   point to (about 820 more).

About 960 of the ROM's 2,640 functions are paired so far. The rest are mostly the N64's own (libultra, the RSP tasks,
the Controller Pak and Rumble Pak, the display lists) or not reached yet. Each pair is then compared by its constants
and calls, and the ones that disagree are read side by side.

Most of what turns up is not a difference in behaviour:

- the PC keeps craft tuning in tables (`CraftTuning`) where the N64 writes each value: the values are the same;
- the compilers inline different helpers (`hal_VecLength` and others);
- PC-only features: the joystick throttle (`Craft_InitSpeed`), force feedback where the N64 rumbles, and the key-binding
  check that destroys the player's craft when keys clash (`Ctrl_CheckBindingConflicts` -> `CraftFx_Kill`).
  The N64 has none of these, and `RE_N64` leaves them alone.

### Differences in the build

| PC function | N64 | PC | N64 address |
|---|---|---|---|
| `PlayerAtst_Reset` ([`src/main/rsmath.c`](https://github.com/bkacjios/rs3d/blob/main/src/main/rsmath.c)) | the player's AT-ST has shields 150 | 300; every other value is the same | 0x800D1088 |
| `Sfx_SpawnGroundImpact` ([`src/main/sfx_jens.c`](https://github.com/bkacjios/rs3d/blob/main/src/main/sfx_jens.c)) | a shot hitting the ground leaves debris, smoke and (level 0xd) embers only when it is the player's | for every shot | 0x8007483C |
| `Frontend_Run` ([`src/frontend/main_frontend.c`](https://github.com/bkacjios/rs3d/blob/main/src/frontend/main_frontend.c)) | no shell: the title menu (`Title_Run`, Start / Options, save slots, Enter Name) is the main menu, and Back from level select returns to it | the Fett shell (`FettMain_FruteLoop`) is the main menu; the title menu is only shown for the first-start language choice, after a game over and from one shell button | 0x800C58A0 |
| `Title_Run` ([`src/frontend/title.c`](https://github.com/bkacjios/rs3d/blob/main/src/frontend/title.c)) | the title menu loads its models: the 3D logo (`frontend/controller`, five `layer_n` nodes), the helmet and the rebel logo | not loaded (1.0 still did, `RE_V10`); 1.2 still draws the logo, so without them the title menu would crash | 0x800C4B90 |
| `Menu_Build` ([`src/frontend/title.c`](https://github.com/bkacjios/rs3d/blob/main/src/frontend/title.c)) | the high score screen is "ELITE ROGUES" (text 0xae, which the PC table still has as `HIGHSCORES`) with only Back | "ROGUES GALLERY" (0xaf), with Erase and its confirm screen (10) | 0x800BA0F0 |

With `RE_N64` the game starts in the title menu, and only closing the window quits, as on the N64, where there is nothing
to quit to. The shell's own pages (pilots, video, sound and controls options) are not reachable; the settings in the
title menu's Options and the ones saved before still apply.

### The front end, side by side

The N64 and PC front ends are the same code ([`src/frontend`](https://github.com/bkacjios/rs3d/blob/main/src/frontend)): the same screen state machine, the same 13 menu screens
built by `Menu_Build` with the same layout, item kinds and scales. The PC version differs in these places:

- **State machine** (`Frontend_Run`). The PC inserted the shell as state 2, so the N64's states 2..10 are the PC's 3..11
  (title, results, three debug menus, scroller, credits, intro, ending), and the PC added a second and third title state
  (after a game over, and the shell's result 13). States 0 (hangar) and 1 (level select) are the same.
- **Options menu** (screen 2). N64: Biographies, Elite Rogues, Passcodes, Game Settings, Sound Settings, **Controller
  Settings**, Back (Showroom after Elite Rogues once unlocked, as on the PC). The PC dropped Controller Settings.
- **Controller Settings** (screen 5). On the N64 it draws the controller with a label on every button for the four layouts
  (Luke's, Wedge's, Janson's and Hobbie's settings). The PC still builds the screen (title "LUKE'S SETTINGS" etc., Back),
  still has the four names in its text table and still loads the `frontend/controller` model, but has no code to draw the
  labels. Not in `RE_N64` yet: it would need that N64 code ported.
- **Language** (screen 9). The N64 lists English, Deutsch and Français, and offers the screen in Game Settings only on PAL
  consoles (on an NTSC console its row stays empty). The PC lists five languages and decides by the memory model
  (`Frontend_IsLowMemory`). Left as on the PC: the PC's data has other languages.
- **Passcodes** (screen 7): 8 letters on the N64, 10 on the PC (see "Passcodes" above).
- The N64 lays its menus out on a 512-unit-wide screen (x offset -256 where the PC has -320, difficulty arrows at +-128
  instead of +-160). That follows the screen, not the game, and stays as on the PC.

### Compared and the same

`Craft_Die` (0x800B0850), the X-wing's tuning in `Xwing_Init` (0x800B42C0), and in `Menu_Build` the start, save slot,
Game Settings, Sound Settings, passcode, difficulty and Showroom screens.
