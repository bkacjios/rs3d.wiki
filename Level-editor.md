`-DRE_EDITOR=ON` (with `RE_MODERN_RENDERER` and `RE_ENHANCEMENTS`) adds the level editor to the standalone EXE, the native
Linux program and the AppImage. On Linux [`src/linux/window.c`](https://github.com/bkacjios/rs3d/blob/main/src/linux/window.c) hands it SDL's events as window messages. Start it
with `-editor [level]` (0..19, see [Missions](Missions)), optionally `-mod <name>`. Without `-editor` the game is unchanged.

The game goes straight into the level and holds it still (edit mode). The editor draws its windows with Dear ImGui over bgfx
([`src/editor/edui_bgfx.cpp`](https://github.com/bkacjios/rs3d/blob/main/src/editor/edui_bgfx.cpp)). The game's own picture fills the middle of the window.

- Hierarchy: the records of `level/lv_N/dat` (actors, points, paths, areas, zones). Right-click a record to focus, duplicate
  or delete it. Double-click it to focus.
- Inspector: name, position, rotation, scale (areas: size, zones: radius), model, the spawn condition (game flag, counter,
  minimum), the other strings, and every raw field as hex and float.
- Scene: hold the right mouse button to look; with it held, W/A/S/D move, Q/E go down/up, Shift is faster and the wheel sets
  the speed. The middle mouse button pans; the wheel alone moves forward. Click to select. The gizmo moves (W), turns (E) and
  scales (R). F focuses the selection; Del, Ctrl+D, Ctrl+Z/Y and Ctrl+S work as usual.
- Add: copies of what the level already has, placed on the ground in the middle of the picture: every model of its plain
  world objects, and one of each type.
- Play (F5): writes the level to `mods\_editor_play` and runs the mission from it. Stop (F5) or the end of the mission comes
  back to edit mode with the edits still in place.

- Project (bottom): every file of the game's archive, as Unity's Project window shows a project's ([`src/editor/asset_ui.cpp`](https://github.com/bkacjios/rs3d/blob/main/src/editor/asset_ui.cpp)).
  A folder tree on the left, the folder's assets as tiles on the right, a search over everything, and a tile size slider. A
  model package (`_HOB` with its `_HMT`) is a folder of its models and textures, and the samples of `sound/samp_SND` are in
  `sound/samples`. Selecting an asset shows it in the Inspector, with a preview at its bottom:
  - models: turned with the mouse (drag turns, wheel zooms, double-click resets), with their textures, and whether the level
    has loaded them;
  - textures and picture lists (explosions, sprites, HUD pictures), the lists animated;
  - backdrops (`backdrop/`): the menus' JPEGs (decoded with stb_image) and the raw pictures the cutscenes and credits cut
    into tiles (`Cutscene_CreateBackdrop`'s format, through the texture decoder), with thumbnails;
  - sounds: Play / Stop, loop, waveform with the loop marked (raw samples, not through the game's MusyX macros). Loop can
    be switched off while it plays: the pass playing is the last;
  - speech (`speech`): its 545 entries with their subtitles from `voice_TXT`, a search over them, and the selected one
    decoded by the game's own GSM decoder (`musyx/gsm.c`, through [`src/editor/editor_audio.c`](https://github.com/bkacjios/rs3d/blob/main/src/editor/editor_audio.c)) to play, with its waveform;
  - songs (`*_SNG`): Play / Stop through the game's MusyX sequencer, with the instruments of the song group in `proj_SND`
    whose MIDI setups name the song (pushed when the level has not pushed it). The preview's tracks have a volume group of
    their own, so it is heard while edit mode keeps the level's music silent. Songs play only while a level is open, and
    the files the game has no song id for (`c2l5_spc01`) do not play;
  - whatever plays stops when the Inspector stops showing its asset (another asset or a record selected, the Animator);
  - text tables, decoded; anything else as hex;
  - animation clips (the walkers' `_walk`, `_start`, `_stop`, `_die` files, [`src/hal/asys.c`](https://github.com/bkacjios/rs3d/blob/main/src/hal/asys.c)): played on their model with
    play / pause, loop, a timeline to scrub and the length of a run (the game sets it from the walker's speed). The clip's
    nodes are listed with their keys. A model with clips lists them in the Inspector, and the one chosen plays in its
    preview. The pose is made as the game's `asys_Sample` / `asys_Apply` make it, its slerp included.
- The Inspector's Model field shows the model's thumbnail. Click it to show the model in the Project window; double-click
  it to select the model; click the circle to choose another from a picker; or drop a model on it from the Project window.
  Only models the level has loaded can be given to an actor (the game looks them up among loaded models only). The others
  are shown dimmed.
- The Animator edits a clip. It is a screen of its own: the Editor and Animator tabs in the middle of the menu bar switch
  between it and the level's windows, and each keeps its state (the clip's unsaved edits too). "Edit in the Animator" in
  the Inspector (on a clip, or on a model playing one of its clips) opens it on that clip; it also takes the clip playing
  in the Inspector, or one chosen from its list. Top to bottom:
  - the clip's model alone in a preview the width of the screen, playing the edited clip with the selected node drawn
    brighter (drag: turn, wheel: zoom, double-click or Reset view: back to the start). Grid X, Y and Z switch on a grid
    plane each: Y is the floor under the rest pose, X and Z stand through the model's origin. The lines through the origin
    take their axis's colour (X red, Y green, Z blue). Axes shows the scene view's axes gizmo in the top right corner,
    turned as the view is; click an arm to look along it (Y: straight down). Drag the
    bar under the preview to share the height with the dopesheet.
  - play / pause, loop, how long one run takes, and the time.
  - a dopesheet: a row per node (named and indented as in the model) with its keys as diamonds, a ruler in seconds and a
    red playhead. Click the ruler or empty space to move the playhead. Click a key to select it; Ctrl+click adds it to the
    selection. Drag to move the selected keys. Double-click empty space to add a key there, and Del deletes the selected
    keys. Right-click a row for the same commands.
  - Add key: keys at the playhead on the selected node, or on every node when none is selected. A new key holds the
    values the node had there, so the motion does not change until you edit it.
  - the selected key's time, position, rotation (as angles; kept as the game's quaternion), scale and pivot. A channel that
    has one value for all of a node's keys gets a value per key when one is changed.
  - Undo / Redo (Ctrl+Z / Ctrl+Y), Save (Ctrl+S) into `mods\<mod>\data\<clip>`, Revert, and
    "Use the game's", which deletes the mod's copy. A node's first key stays at time 0, because the game reads it first.
    A clip the game could not play (keys out of order, arrays of the wrong length) is not saved.
  The game plays the saved clip from the next level start. Only the clips each walker type already plays can be changed;
  a model without clips needs game code to be animated.
- The editor follows Windows' display scale (and the monitor's, when the window moves). It always starts in a window.

[`src/editor/asset_db.cpp`](https://github.com/bkacjios/rs3d/blob/main/src/editor/asset_db.cpp) reads the archive and decodes the assets with the C++ standard library and SDL3 audio only, so it
builds on Linux as well. The rest of the editor's shell is still Windows-only. [`tests/editor/t_assets.cpp`](https://github.com/bkacjios/rs3d/blob/main/tests/editor/t_assets.cpp) decodes every
package, picture list, sample and clip, writes every clip back byte for byte (and again after adding and deleting a key),
and writes contact sheets of model previews, textures and clip poses. `RE_EDITOR_SELFTEST=3` walks
through the asset panels and edits, saves and removes a copy of `atat_walk` in the Animator.

In edit mode nothing spawns or moves, there is no HUD, no speech and no subtitles. The camera is the editor's own:
`editor_AfterCamera` writes it into the active game camera.

## Files and mods

[`src/re/mods.c`](https://github.com/bkacjios/rs3d/blob/main/src/re/mods.c) lets mods replace the game's data without changing `DATA\OUT\DATA.HDR` / `DATA.DAT`:

- Loose files: `mods\<mod>\<group>\<path>`, e.g. `mods\editor\data\level\lv_0\dat`. When a group is registered, every file that
  exists there replaces the file of the same path (`gsys_RegisterResource` patches the directory entry; the load and get-data
  jobs then read the loose file). New paths are not added.
- A whole archive: `mods\<mod>\DATA.HDR` and `DATA.DAT` are read instead of the game's when the game starts with `-mod <mod>`.
  File > Export archive in the editor writes one: the game's archive with the mod's loose files in it.

Save (Ctrl+S) writes `mods\<mod>\data\level\lv_N\dat`. The default mod is `editor`.

## The actor file

[`src/editor/level_dat.c`](https://github.com/bkacjios/rs3d/blob/main/src/editor/level_dat.c) reads and writes `level/lv_N/dat`. Its header comment describes the format. Every record is kept
as its fixed bytes plus the pieces that its pointer fields reach, so unknown fields survive. On writing, the ids (+4), sizes
(+8) and the name table are made again. [`tests/editor/t_level_dat.c`](https://github.com/bkacjios/rs3d/blob/main/tests/editor/t_level_dat.c) checks it against all 20 levels: each one is written
back byte for byte, including after renaming every record and renaming it back.

## Not yet

These are not done yet: terrain, lights, fog and sky (`hmp`, `LevelParams` in the EXE), mission scripts (a trigger graph is
planned), importing new models, and adding new files to a mod (only replacing existing ones). The hangar is not a level:
`Hangar_Init` builds it from `frontend/hangar` and the crafts' models in code, so the editor cannot open it.
