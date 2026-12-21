The hook build (`rogue_re.dll`) is how every function was verified: the DLL is loaded into the original EXE and redirects
each original function to its C version, which can be switched off one by one to compare with the original.

## Repository layout

| path | content |
|---|---|
| `src/<dir>/` | the game code, one file per original source file where its name is known; headers sit next to the code and are included by their path from `src/` |
| [`src/re/`](https://github.com/bkacjios/rs3d/blob/main/src/re/) | not game code: hook runtime, data access macros (`hook.h`), library replacements and start-up of the standalone EXE, input replay |
| `third_party/` | zlib 1.0.9 and libjpeg 6b as submodules, plus INSANE's changes as patches; bgfx, bx and bimg for `RE_MODERN_RENDERER`, with a patch for exclusive full screen; SDL for the native Linux build |
| `docs/` | how the parts of the game work, file formats, versions, deviations |
| `types/`, `annotations/` | C types and the names, prototypes and comments of all functions and globals, as applied to Ghidra |
| `tests/` | differential tests: the original code against ours |
| `tools/` | see "Tools" |
| `cmake/` | toolchain file, import definitions |

The scripts expect this directory inside a project folder that also holds (never committed): `../ROGUE` (the game),
`../work/bin/rogue_game.exe` (the original EXE), `../work/game`, `../work/cd`, `../work/wineprefix`, `../work/logs` (made by
[`tools/setup_wine.sh`](https://github.com/bkacjios/rs3d/blob/main/tools/setup_wine.sh) and the runs) and `../analysis/ghidra` (the Ghidra project and its export).

## The loader

[`tools/patch_exe.py`](https://github.com/bkacjios/rs3d/blob/main/tools/patch_exe.py) copies `work/game/original.exe` to `work/game/ROGUE SQUADRON.EXE`
with one new section `.reimp` holding the import directory plus a descriptor for
`rogue_re.dll` (import `RE_Attach` by name). No original byte moves; only the PE
header's import directory entry, section count, image size and checksum change. The
loader maps `rogue_re.dll` before the EXE entry point; its `DllMain` checks the EXE
(base 0x400000, PE timestamp 0x3777F753) and writes the hooks.

Undo: `cp work/game/original.exe "work/game/ROGUE SQUADRON.EXE"`.

## The hook API ([`src/re/hook.h`](https://github.com/bkacjios/rs3d/blob/main/src/re/hook.h))

```cpp
#include "re/hook.h"

// Call an original function by address (typed function pointer).
RE_FUNC(0x00587A50, void, __cdecl, HAL_Log, (const char* fmt, ...));

// Original globals by address.
#define g_highScoresPath RE_GLOBAL(0x00602CE0, const char*)   // lvalue
#define g_appNameBuf     RE_ARRAY(0x006DF524, char)           // pointer

// Replace an original function: same calling convention and arguments.
bool __cdecl HighScores_Load() { ... }
RE_HOOK(0x004DBAD0, HighScores_Load);
```

At attach, each `RE_HOOK` writes `E9 rel32` (JMP) over the first 5 bytes of the original
function (`VirtualProtect` + `FlushInstructionCache`). All original callers then run the
new code. There is no trampoline: the original body of a hooked function cannot be
called; switch the hook off with `RE_DISABLE` instead to compare.

Calling conventions: `__cdecl`, `__stdcall`, `__fastcall` match MSVC. MSVC `__thiscall`
methods are written as free functions with an explicit `self` first parameter and the
GCC `__thiscall` attribute: `int __thiscall Craft_Update(Craft* self, float dt);`
(equivalent fallback: `__fastcall` with a dummy second `int edx` parameter). Ghidra often
shows MSVC CRT functions as `__thiscall` because of stray ECX use (e.g. `fwrite`); trust the
callers' stack cleanup.

Rules for replacements:
- The original function must be at least 5 bytes long, and nothing may jump into its first 5 bytes. Shorter functions are
  written out and marked `RE_NOHOOK(0xADDR, Fn)`. So are the few functions that take register arguments in the original
  (movie block decoders, old mixer): they are plain C here, called only by our own code.
- Data of the original is reached only through `RE_GLOBAL`, `RE_ARRAY` and `RE_ADDR` (a number),
  never by a plain address, because the standalone EXE places that data elsewhere.
- In the hook build the game has its own static MSVC CRT. Never mix its `FILE*`, heap blocks or `errno` with ours.
- Keep the observable behaviour, including quirks and bugs; note them in a comment. A fix goes behind `RE_FIXES` and into
  [Differences from the original](Differences-from-the-original).
- Returning structs by value differs between MSVC and GCC: use pointers.

## Tools

| script | use |
|---|---|
| `check.sh FILES...` | builds HEAD plus the given files in all variants and compares the hooked functions with the original |
| `fn.py ADDR` | annotated disassembly of an original function |
| `audit_hooks.py`, `check_masks.py`, `partial_masks.py` | the single checks behind `check.sh` |
| `make_image.py`, `check_image.py` | the original data as a linkable object, and the check of the result |
| `patch_exe.py`, `setup_wine.sh`, `run_game.sh` | loading the DLL, Wine setup, starting the game |
| `apply.sh` | applies `types/` and `annotations/` to the Ghidra project and exports it again |
| `camfix/` | a patcher and an `IFORCE2.dll` proxy with only the camera fix, for the original game |

## Tests

Most tests map the original EXE into a 32-bit Linux process, run an original function and our C from the same state, and
compare the results, the calls and all memory. They need `gcc -m32`. The usage is at the top of each test.

```sh
tests/simulation/run.sh t_world
tests/missions/run.sh t_yacht
tests/insane/runh.sh platform/t_ctrl       # any test that uses the harness tests/fett/h.h
```

[`tests/frontend_emu`](https://github.com/bkacjios/rs3d/blob/main/tests/frontend_emu) runs the original and our compiled DLL in an x86 emulator instead (its README).
