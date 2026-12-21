## The standalone EXE

Copy `Rogue Squadron RE.exe` into the game's folder (the one with `BUNDLE.000` and `DATA`) and start it. Useful switches
and environment variables:

| | |
|---|---|
| `-v d3d11`, `-v d3d12`, `-v opengl`, `-v vulkan` | the renderer (`RE_MODERN_RENDERER`); also on the video page of the options |
| `RE_WINDOWED=1` | start in a window; Alt+Enter or F11 switches between window and full screen |
| `RE_LEVEL=N` | straight into mission N (1..19) |
| `RE_LEVEL_SELECT=1` | straight to level select with the last pilot |
| `RE_NO_INTRO=1` | no intro movie or opening logos |
| `RE_RT_DEBUG=1..4` | show how the modern renderer lights the picture: `1` by light source, `2` without terrain, `3` what darkens it, `4` shadows and ambient occlusion alone |

## Controls on a gamepad

The default controls on the Steam Deck and other pads, after Luke's layout of the N64 version. Most can be changed on the joystick page of the options (not pause and the D-pad views); its "defaults" button brings them back.

| | in flight | | in flight |
|---|---|---|---|
| left stick | pitch and turn | right stick | look around; click: look back |
| right trigger | thrust, by how far it is pulled; snowspeeder: right air brake | left trigger | brake, likewise; snowspeeder: left air brake |
| A | boost | X | primary weapon |
| B | secondary weapon (tow cable) | Y | special (S-foils) |
| RB | hold to roll | LB | link weapons |
| D-pad up | behind | D-pad left | close behind |
| D-pad right | cockpit | Start (Menu) | pause |

In the snowspeeder a trigger pulled half way opens that air brake for a tight turn; A gives it speed. In the menus: stick or D-pad, A and Start select, B goes back. A pilot's name needs a keyboard (on the Deck Steam + X). The pad has to be there when the game starts.

## Under Wine, for development

```sh
tools/setup_wine.sh                    # once; idempotent
tools/run_game.sh                      # original EXE with rogue_re.dll (patches the EXE copy if needed)
tools/run_game.sh --standalone         # the standalone EXE (RE_EXE=<path>, default build-exe/)
tools/run_game.sh --original           # unmodified EXE
tools/run_game.sh --timeout 100 --shot 90      # unattended: kill after 100 s, screenshot at 90 s
tools/run_game.sh --standalone --level 2       # straight into mission 2 (RE_LEVEL; --level-intro N: its cutscene first)
tools/run_game.sh --standalone --no-intro      # no intro movie or opening logos (RE_NO_INTRO)
tools/run_game.sh --standalone --level-select  # straight to level select with the last pilot (RE_LEVEL_SELECT)
RE_DISABLE=HighScores_Load tools/run_game.sh   # one hook off (original code); RE_DISABLE=all for every hook
```

The game runs in a normal window; `--original` goes full screen, so it runs inside a Wine virtual desktop. Each run writes `work/logs/<date>-<mode>.*`:

| File | Content |
|---|---|
| `.wine.log` | Wine stderr (`WINEDEBUG=-all` unless you set it) |
| `.game.log` | the game's own debug log (enabled by env `ROGUE_ENABLE_LOGFILE`) |
| `.re.log` | rogue_re.dll: hooks installed, messages from `re_Log` |
| `.<N>s.png` | screenshots from `--shot` |

### What the original EXE needs from Wine

- Registry ([`tools/rogue.reg`](https://github.com/bkacjios/rs3d/blob/main/tools/rogue.reg)): `Driver=D3D`, `VDEVICE=DirectDraw HAL` (wined3d's device
  name), `SoundCard=TRUE`, `CD Path=D:\`. The game is 32-bit, so under a WoW64 prefix
  the key is `HKLM\SOFTWARE\Wow6432Node\LucasArts Entertainment Company LLC\Rogue Squadron\v1.0`.
- CD check (`FUN_004ec466`, runs because the flag at 0x0060DB0C is 1): `CD Path` must be a
  CD-ROM drive (`HKLM\Software\Wine\Drives d:=cdrom`), `<CD>\Rogue\Data\bundle.000` must
  **not** open for writing (the game uses `fopen(...,"w")`, which would truncate it: the
  mirror in `work/cd` is read-only), the volume label must start `ROGUE_1_00`
  (`work/cd/.windows-label` = `ROGUE_1_000`), and `rogue\images\zScrnWipePageflip.TGA`
  (inside `DATA\BUNDLE.001`) must be 0xB00000 bytes. Game data is then read from `D:\Rogue\Data\`.
- Game log: the game appends to `<NAME>.LOG` in its cwd if env `<NAME>_ENABLE_LOGFILE` is
  set; NAME is the EXE name cut at the first space or dot (`ROGUE`, `ORIGINAL`).
- `PlayerProfiles\` must exist (installer-created) or high scores cannot be saved.
