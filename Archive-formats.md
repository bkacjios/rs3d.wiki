What the executable does with its archives. Addresses are rogue_game.exe virtual addresses.
Types: `decomp/types/71_bundle.h`. Annotations: [`annotations/functions.tsv`](https://github.com/bkacjios/rs3d/blob/main/annotations/functions.tsv).

## 1. BUND bundles (INSANE `Libs/insane/source/FILE/Bundle.c`, module `insane_bundle`)

| Address | Name | Role |
|---|---|---|
| 0051e6d8 | Bundle_Register | Publishes `LECMODULE=insane_bundle`, `DEBUG=insane_bundle`, `FILIO=insane_bundle` |
| 0051e765 | Bundle_Config | Tag list: 1 name format (`BUNDLE.%03d`), 2 base dir, 3 lookup log, 4 disk-swap callback, 5 loose-file dir, 6 add data search dir |
| 0051e8eb | Bundle_Startup | Loads every BNHD into memory |
| 0051ed88 | Bundle_Open | Name lookup (FILIO open) |
| 0051f621 | Bundle_HashName | Bucket hash |
| 0051fa04 | Bundle_OpenDataFile | Finds the file that holds BNDT |
| 0051ec8a | Bundle_FindLastDataBundle | Highest-numbered bundle in the current dir that has BNDT |
| 0051f725 / 0051f8cf / 0051f89f | Bundle_Read / Seek / Tell | Entry I/O |

Game configuration (`004ea42c` LecMain, `004ec466` CD check): tag 2 = `\scoundrel\data\fett\`,
tag 4 = `005036f0` (game disk-swap prompt), tag 3 = argument of `/l` (lookup log), tag 6 =
`<registry "Source Dir">Rogue\Data\` (normal) or `<registry "CD Path">\Rogue\Data\` (CD mode, after the
volume label check). Tag 5 (loose-file override dir) is never set by the game.

### bucket hash [confirmed]

`Bundle_HashName(name, hdr)` (`0051f621`), with `toupper` = CRT `005a2b90`:

```c
u32 h = strlen(name);
if (hdr->hashType != 0) {            /* byte at BNHD +0x00; 12 in all files */
    u32 s = 0xABCD;
    for (each char c) { s = s * 37 + toupper(c); h ^= s; }
} else {
    for (each char c) h += toupper(c);
}
bucket = h & (u16)(bucketCount - 1);  /* mask kept in BundleInfo.hashMask */
```

All arithmetic is 32-bit unsigned. The hashed string is the full path as stored, without drive,
e.g. `\SCOUNDREL\DATA\FETT\GENERAL\SOUNDS\TRIVIA1.SAD`; `toupper` makes the hash case-insensitive.
Checked on all 5 BNHD files: 342 of 342 entries sit at the bucket this formula gives.

Name normalization before hashing (in `Bundle_Open`):
1. A name not starting with `\` and without a drive (`X:`) gets the base dir (tag 2) prepended.
2. Every `\\` pair is collapsed to one `\` (only doubled backslashes; `/` is not converted).
3. A leading `X:` is skipped.

Collision handling: `bucket[b]` holds the directory index of the first entry with that bucket, or N
when empty. Lookup scans the directory **linearly from `bucket[b]` to N - 1** and compares every
record (no stop when the bucket number changes). The directory is therefore sorted by bucket, and
colliding names simply follow each other. To add a name: compute its bucket, insert its record after
the last record with a bucket <= b, and set `bucket[b]` to the first record of that bucket (then fix
all later bucket values, which shift by one).

Compare: the query is upper-cased and XORed with `nameKey` byte by byte, including the NUL; it
matches when both strings reach the XORed terminator (`nameKey`) together. Stored names must
therefore already be upper case.

### BNHD header fields [confirmed]

`Bundle_Startup` reads the 16-byte file head (`BUND`, size, `BNHD`, size; big-endian), allocates
0x66 + BNHD size, reads the BNHD payload to +0x66 and sets up `BundleInfo`:

| BNHD offset | Read as | Meaning |
|---|---|---|
| 0x00 | u8 | Hash selector: nonzero = multiplicative hash above, 0 = additive hash. Only this byte is read; the value 12 has no other use |
| 0x06 | u32 LE (unaligned) | Bucket count B. Bucket table at +0x22, directory at +0x22 + 2*B. Mask = low 16 bits of B, minus 1 |
| 0x0A | u32 LE (unaligned) | Entry count N (loop bound of the scan) |
| 0x0E | u8 | Name XOR key (0xAA). The byte at 0x0F is not read |
| 0x01..0x05, 0x0F..0x21 | - | Never read |

So the pairs are u32 fields: 0x06..0x09 = B (high half 0), 0x0A..0x0D = N (high half 0). Directory
record +0xD0..+0xFB (44 bytes) is never read. BNDT data start = 16 + BNHD size + 8
(`BundleInfo.dataOffset`); entry file offset = dataOffset + record offset.

### which bundles are opened, in what order [confirmed]

Index (BNHD) loading, `Bundle_Startup`: opens `BUNDLE.000`, `BUNDLE.001`, ... `BUNDLE.049` through
the chained FILIO (stdio, current dir = install dir) and stops at the first number that fails to open.
In the shipped install this reads root `BUNDLE.000`, `BUNDLE.001` (BNHD only), `BUNDLE.002`;
`BUNDLE.003` (ifpr) fails the `BUND` check ("Bundle Module: Invalid Bundle file", skipped);
`BUNDLE.004` does not exist, so loading stops. `DATA/BUNDLE.00x` are never used as indexes. Bundles are
appended to `g_bundleList` in number order.

Data (BNDT) access, `Bundle_OpenDataFile` (on first read of an entry): closes any other bundle's open
data file (only one is open at a time), then tries `<searchdir><BUNDLE.00n>` for each search dir in
order: dir 0 = "" (current dir), dir 1 = the tag-6 dir (`...\Rogue\Data\`). A candidate is accepted
only if its length > dataOffset. Root `BUNDLE.001` (96834 bytes, no BNDT) fails this test, so its data
comes from `Rogue\Data\BUNDLE.001` on the source/CD. Root `BUNDLE.000`/`.002` hold their own data.
If no dir works, the disk-swap callback (tag 4) is called with the bundle number and an attempt
counter, and the search repeats until the callback returns nonzero (then the read fails).
So yes: the BNHD-only copy is the index for the CD copy that holds BNDT (the CD copy's own BNHD is
not read; the two must be identical).

Lookup order for a name (`Bundle_Open`, read-only modes only; `r`, `rb`, not `r+`):
1. If tag 5 is set: loose file `<looseDir><path without drive>` (never in the game).
2. Pass 0: bundles whose data file is currently open (at most one: the last one read from).
3. Pass 1 (only if no data file is open): the bundle numbered `Bundle_FindLastDataBundle()` = the
   highest `BUNDLE.000..009` in the current dir that contains BNDT (`BUNDLE.002` in the install).
4. Pass 2: all other bundles in number order.
5. Fallback: open the name as a plain file through the chained FILIO ("Open Unbundled").

First match wins. A name present in several bundles therefore resolves to the bundle that was read
last, not to a fixed priority; the shipped bundles hold disjoint names (`BUNDLE.002` holds `*_P.SLB`).
`$PRE_DISK_SWAP$` as a file name closes all bundle data files (`004ec147`).
Quirk: the "Looking for file %s (Hash %hx)" trace prints an uninitialized hash (computed later).

## 2. DATA.HDR / DATA.DAT (gsys resource manager)

Not INSANE. Loaded by gsys (`00586a00` gsys_SetupPCResourceManager, `00586b90`
gsys_RegisterResource, `005864c0` gsys_LoadResource, `00587480` gsys_GetResourceLength, `00586750`
gsys_GetData, `00587060` gsys_FindResource).

### node flag 0x02 and field +0x08 [confirmed from code]

- Node +0x08 is the **packed (compressed) size**; 0xFFFFFFFF means stored uncompressed. When it is not
  -1, `gsys_LoadResource` reads the packed bytes to the end of a (size + 0x40) buffer for in-place
  decompression, then fails with "gsys_LoadResource(): Compressed resources are no longer supported!"
  (`gsys_GetData` has the same message). The PC build cannot load compressed nodes; none exist.
- Flag 0x04: the length is node +0x08 instead of +0x04 (`gsys_GetResourceLength`, LoadResource read
  size). Never set in the shipped file.
- Flag 0x40: load data immediately even when the request does not ask for it (request flag bit 0).
  Never set in the shipped file.
- Flag 0x80: group node (FindResource walks into it; GetResourceLength refuses it).
- Flag 0x02: **not tested by any PC code** (no `& 2` on a node flag word anywhere in the executable).
  It is an N64 build-tool leftover; its correlation with byte-stream payloads (JPEG, text, samples)
  suggests the N64 meaning "needs endian swap/fixup". Preserve it when repacking.
- Sub-archive header +0x04 (directory size) is masked with 0x7FFFFFFF by gsys_RegisterResource;
  node count = size >> 5.

## 3. `*_TXT` string tables [confirmed]

Decoded by `0048ca90` (src/main/TextResource.c), not by INSANE:

```
u16 languageCount;      /* 5 */
u16 stringCount;        /* N */
u32 blockOffset[languageCount + 1];   /* block L = [blockOffset[L], blockOffset[L+1]) */
block: u16 stringOffset[N] (plain, relative to block start), then the string bytes
```

Only the bytes after the offset table are obfuscated, as **one chain over the whole language block**
(strings, NUL terminators and the `*` pad bytes that align each string to 2):

```c
u8 key = 0xF5;
for (i = 2 * N; i < blockSize; i++) { u8 enc = b[i]; b[i] ^= key; key = enc; }
```

So the first string byte of each language block uses key **0xF5**; every later byte (including the
first byte of later strings) uses the previous encoded byte. Verified on `game_TXT` (all 5
languages decode to readable text). `front_TXT` uses the same block chain.

`voice_TXT` differs. The `TextSay` path of `0048ca90` loads the block without decoding; each string
is decoded on use by `0048cd69` into the buffer `0x64c208`, with the chain **restarted at 0xF5 for every
string** and the result upper-cased (a..z to A..Z):

```c
u8 key = 0xF5;
do { u8 enc = *p; u8 c = enc ^ key; if (c > '`' && c < '{') c -= 0x20; *p++ = c; key = enc; } while (c);
```

Its pad bytes (`*`) are stored raw (outside any chain). So the first
byte key is 0xF5 in all three tables; in `game_TXT`/`front_TXT` only the first string of each
language block starts a chain, in `voice_TXT` every string does.
