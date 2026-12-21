Libs/insane/source/FILE of the INSANE runtime . Types: `decomp/types/71_bundle.h`,
`72_file.h` (DLL mirror [`src/Libs/insane/source/FILE/file.h`](https://github.com/bkacjios/rs3d/blob/main/src/Libs/insane/source/FILE/file.h)). Source: `decomp/src/Libs/insane/source/FILE/`.
Bundle.c (the BUNDLE.nnn archive layer) is described in `formats.md`; LecShare naming and the
register list in `insane_core.md`.

## Modules

| Module (file) | Address range | Publishes | Acquires (game param) |
|---|---|---|---|
| stdio (`?stdio.c`) | 00520a20..00520b30 | `FILIO=insane_stdio` | nothing |
| Bundle.c | 0051e6b0..0051fa04 | `FILIO=insane_bundle`, `DEBUG=insane_bundle` | `FILIO.chainto` ("FILIO=insane_stdio"), `MEMORY.buffers`, `VIRTHERC.debug` |
| zfilio/zfilio.c | 0051e020..0051e665 | `FILIO=insane_zfilio` | `FILIO.chainto` ("FILIO=insane_bundle"), `MEMORY.buffers`, `VIRTHERC.debug` |
| Cache.c | 0051fbe0..005208ed | `FILIO=insane_cache`, `DEBUG=insane_cache` | `FILIO.chainto` ("FILIO=insane_bundle"), `MEMORY.buffers`, `VIRTHERC.debug` |
| stdfile (`?stdfile.c`) | 0051d2a0..0051d5ad | `FILE=insane_stdfile` | `FILIO.chainto` ("FILIO=insane_cache") |
| Cdstream.c (streamer) | 0051d5f0..0051df9f | `STREAMER=insane_streamer` | `MEMORY.workspace`, `FILIO.io` ("FILIO=insane_zfilio") |
| directory (`?directory.c`) | 00520b50..005211d0 | `DIRECTORY=insane_directory` | `FILE.io` ("FILIO=insane_bundle": names no FILE, so the first FILE, insane_stdfile; unused) |

Every module also publishes `LECMODULE=insane_<name>` = `{Register, Unregister, Startup, Shutdown}`.
Funcmap corrections: 0051927d..0051c12c are clami interpreter code (lexer/compiler, now `Clami_*`,
source in [`src/Libs/insane/source/clami/Exec.c`](https://github.com/bkacjios/rs3d/blob/main/src/Libs/insane/source/clami/Exec.c)), 0051c400..0051d12d are palette quantizer helpers
used by Fett `O_graph.c` (`Pal_*`), 0051d3da..0051d5ad belong to stdfile (not streamer),
0051e5e1/0051e665 to zfilio (not Bundle), and 00520df7/00520e7d/00520f09/005210a1 (plus probably
00521148..005211d0) to directory (not zlib; zlib 1.0.9 starts at 005211e4 `gzopen`).

The FILIO tables of stdio, zfilio and cache have 7 slots (Open, Close, Read, Write, Tell, Seek,
Flush); there is no Length slot (cache's table is followed by a 0, zfilio's by the ".gz" string).
Length exists only in the FILE (stdfile) table, computed by seek/tell.

## Chain order

The register list (0x60d450, entries 10..16 at 0x60d498) passes each FILE module a config string
that `Acquire` uses to pick its lower layer:

```
FILE.app (game)      -> FILE=insane_stdfile -> FILIO=insane_cache -> FILIO=insane_bundle -> FILIO=insane_stdio -> CRT fopen
STREAMER.spooler     -> STREAMER=insane_streamer -> FILIO=insane_zfilio -> FILIO=insane_bundle -> FILIO=insane_stdio
FILIO.app (game)     -> FILIO=insane_stdio (raw disk: CD checks, BUNDLE.nnn probes in 004ec147)
DIRECTORY.app (game) -> DIRECTORY=insane_directory (Win32 FindFirstFile, CRT _chdrive/_getcwd/rename/remove)
```

So ordinary game file access (`FILE.app`, also clami's `FILE.io` etc.) is cached, then resolved in
the bundles, then on disk. Movie streaming (AnimPlay `STREAMER.spooler`, SMUSH `.snm`) bypasses the
cache and goes through zfilio. Each layer forwards a name it does not handle to the next, so special
names travel down the chain:

- `$CACHE_PRE_DISK_SWAP$`: handled by the cache (below).
- `$PRE_DISK_SWAP$`: the cache treats it as an ordinary name, so it reaches Bundle_Open, which
  closes every open bundle data file (returns 0).

The game opens both through `FILE.app` (004ec147, the CD swap routine) before it asks for another
disk, then probes `BUNDLE.000..009` through `FILIO.app`.

## stdio

Thin CRT wrapper (game's static CRT). Open with a mode starting with `w` first `remove()`s the file.

## stdfile (FILE=insane_stdfile)

`StdFileVtbl`: the 7 FILIO calls forwarded to the chain, plus Length (tell / seek end / tell / seek
back), Gets (fgets via Getc; no NUL when the buffer fills), Eof (Tell >= Length), Printf (vsprintf into a
500-byte stack buffer, no bound), Getc, Putc. The FILE handle is the chained handle; no own state.

## Cache (FILIO=insane_cache)

Whole-file RAM cache for read-only binary opens.

- Cacheable: mode starts `r`/`R`, second char not `t`/`T`, third char not `+` (quirk: `"r+"` counts).
  Other modes pass through (`CacheFile.file` = chained handle).
- Entries (`CacheEntry`, header 0x128 bytes + 1 flag byte per 2 KB sector + the file data) are keyed by
  name (case-insensitive). A file is cached if its size < `g_cacheMaxFileSize` (2,000,000) and
  `g_cacheBytesUsed + size <= g_cacheBudget` (5,000,000) after evicting idle entries from the LRU end.
  `Cache_Config` (tags 1 budget, 2 max size) exists but the game never calls it.
- The data is not read at open. `Cache_Read` loads the not-yet-loaded sector span covering the request
  with one chained read, marks those sectors loaded and copies from RAM. The chained file stays open
  while the entry has references; a reopen of an idle entry reopens it only if some sector is still
  unloaded.
- List order: in-use entries at the front (an open moves its entry to the head), idle entries after
  them from most to least recently closed. Eviction walks from the tail while the tail entry is idle.
- Opening a cached name for writing fails while it is open, else drops the cached copy.
- `$CACHE_PRE_DISK_SWAP$`: frees every idle entry and sets `discardOnClose` on the in-use ones (freed at
  their last close instead of staying cached); the open returns 0.
- Debug (`DEBUG=insane_cache`): flag 0x80000 traces Open/Close, 0xc0000000 redraws a list of the
  entries (refcount, size, name, totals) in the VIRTHERC debug window after every open/close.

## zfilio (FILIO=insane_zfilio)

Transparent gzip reading. A read-only open (`r`/`R`, no `+`) of a name whose extension matches one of
`g_zfilioExts` (case-insensitive, max 50; built-in `.gz`; the game's main adds `.znm` through
`Zfilio_Config(1, ".znm", 0)`) calls zlib 1.0.9 `gzopen(name)`. When that succeeds the uncompressed
size is read from the last 4 bytes (gzip ISIZE, little endian) through the chained FILIO. Reads
`gzseek` only when the logical position moved; Seek only sets the position (END = ISIZE + off);
Flush = `gzflush(Z_FINISH)`. If `gzopen` fails, or for other names/modes, the file is opened through
the chain and every call is forwarded.

On-disk format: a plain gzip stream (RFC 1952). `gzopen` uses the CRT `fopen` directly, so a
compressed file must exist as a loose file on disk; it cannot come from a bundle. `.znm` would be a
gzipped SMUSH movie (`.snm`), read through the streamer. No shipped file uses it: the CD has no `.znm`
or `.gz` file, and no file in the extracted bundles starts with the gzip magic `1f 8b`.

## Streamer (Cdstream.c, STREAMER=insane_streamer)

Sequential ring-buffer reader for movies (`StreamerVtbl`: Create, Destroy, SetSource, IsRestartReady,
Pump, GetFrame, Reset, GetFillPercent; handle `CdStream`, 0x110 bytes).

- Create(bufSize, maxFrame): ring of `bufSize & ~0x7ff` bytes plus `maxFrame` bytes of slack.
- SetSource(name, offset): checks the file opens ("rb"), stores the name (0 = same file, seek only),
  arms an open. The next Pump (OpenPending) opens it (on failure calls `swapFn(1, name)` until it
  returns nonzero), seeks to `offset & ~0x7ff`, records `restartPos = writePos`, `skip = offset & 0x7ff`.
- Pump(maxBytes): reads whole 2 KB sectors into the free part of the ring, at most `maxFrame` right
  after an open, else `maxBytes`, keeping one sector between writer and reader. A short read seeks back
  and calls `swapFn(0, 0)` (CD error).
- GetFrame(size): advances past the previous frame, then returns a pointer to `size` contiguous bytes
  (the part that wrapped past the ring end is copied into the slack). Returns -1 when not buffered yet,
  0 once after a restart (readPos jumps to restartPos), -2 when `size > maxFrame`; `size < 0` rewinds
  to the restart point. The first frame after a seek skips `skip` bytes.
- GetFillPercent: buffered share of the ring, 100 when the file is read to its last sector.

## Directory (DIRECTORY=insane_directory)

`DirectoryVtbl`: List(dir, out[][64], max, pattern, flags) (subdirectories first unless flags&1,
files unless flags&2; find handles are leaked), GetCwd (with trailing `\`), ParentDir, MakePath
(resolves `.`/`..` and drive letters via _chdrive/_getcwd), ListDrives (A:..Z: of type removable,
fixed, remote, CD), Exists (FindFirstFile), Rename (MoveFile), Remove.
