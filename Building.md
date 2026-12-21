You need your own copy of the game: the build takes the game's data from your original EXE (1.2, CD, GOG or Steam). The
repository holds no original game data, and nothing a build makes from your copy may be published.

## Windows EXE (cross-compiled)

Needs `i686-w64-mingw32-gcc`, CMake, Ninja (or make) and `python3` with `pefile`.

```sh
git submodule update --init
cmake -S . -B build-exe -G Ninja -DRE_STANDALONE=ON -DRE_ORIGINAL_EXE=<your ROGUE SQUADRON.EXE>
cmake --build build-exe                                   # -> build-exe/Rogue Squadron RE.exe
```

Put the EXE in the game's folder and start it. Without `RE_STANDALONE` the build makes the hook DLL instead
(`build/rogue_re.dll`), which is loaded into the original EXE: see [Running](Running) and [Hooking](Hooking-tools-and-tests).

## Native Linux

A 32-bit Linux program without Wine, over SDL3 ([`src/linux/`](https://github.com/bkacjios/rs3d/blob/main/src/linux/) stands in for the Windows functions). It has the OpenGL and
Vulkan renderers only. Force feedback is SDL's rumble. Needs a 32-bit capable gcc and the 32-bit X11, Wayland, OpenGL,
Vulkan and sound libraries.

```sh
git submodule update --init
cmake -S . -B build-linux -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/i686-linux.cmake
cmake --build build-linux                                 # -> build-linux/rogue_squadron_re
cd <the game's folder> && <repo>/build-linux/rogue_squadron_re    # or name the folder in RE_GAME_DIR
It starts borderless over the whole screen or as chosen on the video page, with `RE_WINDOWED=1` in a window; Alt+Enter or F11 switches. `-v vulkan` or `-v opengl` picks the renderer.
What the Windows version keeps in the registry is in `rogue_re.ini` in the game's folder.

### AppImage, for the Steam Deck

```sh
cmake -S . -B build-appimage -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/i686-linux.cmake -DRE_APPIMAGE=ON
cmake --build build-appimage                              # -> build-appimage/Rogue_Squadron_3D-x86_64.AppImage
```

One file with the game's data from `RE_APPIMAGE_GAME_DIR` (default: the folder of `RE_ORIGINAL_EXE`), so never publish it. With
`-DRE_APPIMAGE_GAME_DIR=` the data stays out and the AppImage looks for it in its own folder. Needs `mksquashfs`; downloads the AppImage runtime. It runs with glibc 2.39 (SteamOS 3.6) and later and uses the system's 32-bit graphics,
sound and X11 libraries. Settings and saves are in `~/.local/share/rogue-squadron-re`.

## Build options

| Option | Default | What it does |
|---|---|---|
| `RE_STANDALONE` | OFF | build `Rogue Squadron RE.exe`, which runs without the original EXE, instead of the hook DLL |
| `RE_GOG` | standalone ON | the two patches of the GOG/Steam EXE: no CD check, no heap damage in the menus after a won mission |
| `RE_FIXES` | standalone ON | crash fixes; see [Differences from the original](Differences-from-the-original) |
| `RE_ENHANCEMENTS` | standalone ON | things the original never did: menus at the chosen resolution, windowed mode, wide screen and more |
| `RE_MODERN_RENDERER` | OFF | Direct3D 11/12, OpenGL and Vulkan over bgfx, with their own video settings (standalone only) |
| `RE_SDL` | OFF | SDL3 in place of the old Windows interfaces, settings in an INI file (standalone only) |
| `RE_EMBED_DATA` | OFF | the game's data inside the EXE: one file that is the whole game |
| `RE_EDITOR` | OFF | the [level editor](Level-editor) |
| `RE_V10` | OFF | the code of the first release, 1.0, where it differs from 1.2; see [Versions](PC-versions) |
| `RE_N64` | OFF | the Nintendo 64 release's game code where it differs from the PC; see [Nintendo 64](Nintendo-64) |

The switches are independent. With the hook DLL the first three default to OFF, which is the original behaviour; a plain
1.0 is `-DRE_V10=ON -DRE_GOG=OFF -DRE_FIXES=OFF -DRE_ENHANCEMENTS=OFF`.

### Details

- `-DRE_STANDALONE=ON`: build `Rogue Squadron RE.exe`, which runs without the original EXE, instead of the hook DLL.
  `tools/make_image.py` makes an object file of the game's data from your original EXE (`-DRE_ORIGINAL_EXE=<path>`, default
  `../work/game/original.exe`; needs Python with `pefile`), and the linker places it like any other; the code reaches it
  with `RE_GLOBAL`, `RE_ARRAY` and `RE_ADDR` only. To check that no original address is left, build with
  `-DRE_IMAGE_BASE=0x10000000` and run `tools/check_image.py` on its `rogue_re.exe`. The result contains copyrighted data: never publish it. The
  libraries the game was linked with are replaced (`src/re/libs.c`): the compiler's C library, with the parts of the
  MSVC 5 debug CRT that the game can notice rewritten in `src/re/libs_crt.h`, and the original releases of zlib 1.0.9
  and libjpeg 6b (submodules in `third_party/`, so run `git submodule update --init` first) with INSANE's changes applied
  from `third_party/patches/` at configure time (needs `patch`). Checked against the EXE's own library code with
  `tests/insane/run_libs.sh`. Run it with `tools/run_game.sh --standalone`.
- `-DRE_V10=ON`: the code of the first release, 1.0, where it differs from 1.2 (`#ifdef RE_V10`). Default: OFF. The
  addresses and the game's data still come from the 1.2 EXE, so this cannot hook a 1.0 EXE, and differences that are only
  in the data stay as in 1.2. List: [PC versions](PC-versions), "The `RE_V10` build".
- `-DRE_N64=ON`: the game code of the Nintendo 64 release (USA 1.0) where it differs from the PC (`#ifdef RE_N64`).
  Standalone only. Default: OFF. It still uses the PC's data and platform code, so only the game's behaviour changes. List:
  [Nintendo 64](Nintendo-64), "The `RE_N64` build".
- `-DRE_GOG=ON`: the two patches of the GOG/Steam EXE: no CD check, and no heap damage in the menus after a won mission.
- `-DRE_FIXES=ON`: crash fixes (`#ifdef RE_FIXES ... #else <original> #endif`): that same menu fix, and safer variants where
  the original crashes, reads uninitialised stack or needs the setjmp/longjmp trick. It leaves the CD check on. List:
  [Differences from the original](Differences-from-the-original).

- `-DRE_ENHANCEMENTS=ON`: things the original never did. So far: the menus use the resolution chosen in the options
  (`src/dx_glue/menu_scale.c`; the original shows them in 640x480), the game goes on without the focus, and Alt+Enter or F11 switches
  between a window and a borderless full screen (`src/dx_glue/windowed.c`; start in a window with `RE_WINDOWED=1`). The mouse is
  captured only during missions. The options
  list the resolutions that the system reports and apply them at once, wide ones show more to the sides in missions, and sound is
  queued 100 ms ahead instead of 680.
- `-DRE_MODERN_RENDERER=ON` (standalone only, default OFF, in progress): a third video driver beside Glide and Direct3D 6, on
  bgfx (`src/bgfx_glue/`). It adds Direct3D 11, Direct3D 12, OpenGL and Vulkan to the video devices; start the game with
  `-v d3d11`, `-v d3d12`, `-v opengl` or `-v vulkan` to choose one, or pick it on the video page of the options, which also
  gets antialiasing, texture filtering, lighting, ambient occlusion (SSAO, HBAO, GTAO), fog by the distance from the eye,
  Wide screen, Full terrain, Full models and the choice of window, borderless or full screen. The audio page gets a master volume. Test: `tests/renderer/run_bgfx_shaders.sh <build dir>`.
  To see how the ray-traced lighting works, set `RE_RT_DEBUG` before starting the game: `1` colours the 3D picture by how
  it is lit (red terrain, green painted by its artist, blue the game's lights), `2` leaves the terrain out, `3` shows what
  darkens it (blue sun shadow, yellow turned from the sun) without the blur, `4` the darkness of shadows and ambient
  occlusion alone.
- `-DRE_SDL=ON` (standalone with `RE_MODERN_RENDERER`, which it turns on; default OFF, in progress): SDL3 in place of the old
  Windows interfaces, sharing code with the native Linux build (`src/sdl/`). So far: the settings are in `rogue_re.ini` in the
  game's folder in place of the registry (the first start copies what the registry has), and the game reads `DATA` from its own
  folder if it is there, so it needs no installation. Window, input and sound still use Windows directly. Force feedback is
  SDL's rumble on pads and joysticks, so it needs no `IFORCE2.dll`.
- `-DRE_EMBED_DATA=ON` (standalone on Windows; default OFF): the game's data (`BUNDLE.nnn` and `DATA` from
  `RE_EMBED_GAME_DIR`, default the folder of `RE_ORIGINAL_EXE`) go into the EXE, which is then all there is to the game. The
  first start unpacks them to `%LOCALAPPDATA%\Rogue Squadron RE`, and the game runs there: saves and `rogue_re.ini` are kept
  there too. One file with the game's data, so never publish it.

