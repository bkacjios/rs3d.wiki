Both versions check a typed code by its checksum alone: CRC-32 (reflected polynomial 0xedb88320, start value 0xfac5fac5,
no final xor). The PC hashes 10 characters, A-Z, filled up with `-`; the N64 hashes 8, from a wheel of A-Z, `!`, `?` and
`&`. The table's position is the bit the code sets, so the same entry does the same thing on both, with the differences
noted. Any code with the right checksum works, so a guessed code works as well as the original.

Codes without a mark are published ones. Effects are read from the code, not tried in the game.

| Entry | PC code | N64 code | Effect |
|---|---|---|---|
| 0 | `WIMPAMI` | `GAMEFLO!` ⁴ | levels 0..15 selectable |
| 1 | `KOELSCH` | `KOELSCH` | the V-wing becomes the car |
| 2 | `WOOKIEPELT` | `FARMBOY` | Millennium Falcon selectable |
| 3 | `GOODGUYTIE` | `TIEDUP` | TIE interceptor selectable |
| 4 | `FELLOWSHIP` ² | `HALIFAX?` | 1.0: the next code is the key of an extra ship (empty in 1.0); 1.2: no effect. N64: the next code typed unlocks the Naboo Starfighter (`!YNGWIE!` is published) |
| 5 | `CNDDOBY` | `BLAMEUS` ⁴ | plays the ending once, with the picture "team" |
| 6 | `FORCEWIZ` ² | `ACE` | the craft start with less health (X-wing: 40 instead of 150) |
| 7 | `MARIOHEAD` ² | `ICHHELD` ⁴ | title-screen face 1 |
| 8 | `JENSHEAD` ² | `PSYLOCK` ⁴ | title-screen face 2 |
| 9 | `HOLGIHEAD` ² | ? | title-screen face 3 |
| 10 | `BASTIOHEAD` ² | ? | title-screen face 4 |
| 11 | `CREDITS` | ? | title-screen face 5 (often listed as "plays the credits") |
| 12 | `CHIPPIE` | `RUDIBUBI` ⁴ | title-screen face 6 |
| 13 | `DIRKHEAD` ² | `CHIPPIE` | title-screen face 7 |
| 14 | `TOBIHEAD` ² | `TOBIASS` ⁴ | title-screen face 8 |
| 15 | `CHICKEN` | `SIRHISS` ⁴ | title-screen face 9, and play as an AT-ST (not on levels 10, 15 and 17). N64: face 9 only |
| 16 | `BLAMEUSALL` ² | `HARDROCK` ⁴ | title-screen face 10 |
| 17 | `RUDIHEAD` ² | ? | title-screen face 11 |
| 18 | `THOMASHEAD` ² | `FLYDODGE` ⁴ | title-screen face 12 |
| 19 | `MAESTRO` | `MAESTRO` | music player in the high score menu (saved) |
| 20 | `DIRECTOR` | `DIRECTOR` | cutscene viewer in the high score menu (saved) |
| 21 | `JULIANHEAD` ² | `CREDITS` | plays the credits |
| 22 | `IAMDOLLY` | `IGIVEUP` | a death costs no life |
| 23 | `WEASELEYE` ² | `RADAR` | nothing reads it |
| 24 | `TOUGHGUY` | `TOUGHGUY` | all weapon and shield upgrades when a pilot is created or loaded |
| 25 | `FLOHEAD` ² | `CHICKEN` | the title screen leaves the front end instead of going to level select. N64: starts the AT-ST level at once, no face |
| 26 | `BANTHADUNG` ² | `WOMPRAT!` ¹ | levels 0..16 selectable |
| 27 | `FXWYGOG` ³ | `WOISTHAN` ¹ | levels 0..17 selectable |
| 28 | `OOMPAWAMPA` | `DEADDACK` | levels 0..18 selectable |
| 29 | `DIZZYSNOW` ² | none possible | snowspeeder turns twice as hard with one air brake while the throttle axis is forward |
| 30 | `USEDAFORCE` | none possible | allows the video modes below 640x480 (saved; `HARLAND1` works too) |
| 31 | `WOLVERINE` ² | none possible | other stick response: one axis * 1.5, the other * 0.7 |
| 32 | `BARRYALLEN` ² |  | nothing reads it |
| 33 | `GUNDARK` |  | force feedback: engine rumble; explosions felt further away (saved) |
| 34 | `LEIAWRKOUT` |  | force feedback: kicks on throttle changes; explosions as 33 (saved) |

- ¹ found by searching all codes for the checksum and picking the word by eye
- ² guessed: a word or name that gives the checksum; the original may be spelled otherwise
- ³ made up: letters that give the checksum; the original is not known
- ⁴ candidate from the search, less certain than ¹
- "saved": kept in the saved settings; the other codes last until the game is quit.
- Entries 7..18 are exclusive: entering one clears the other eleven.
- The original PC 1.0 code for the car is `KOELSCH___`, which cannot be typed: the box fills up with `-`, not `_`. With
  `RE_FIXES`, `KOELSCH` works.

How the PC checks a code is in [Front end](Front-end); the code and its table are in [`src/frontend/cheats.c`](https://github.com/bkacjios/rs3d/blob/main/src/frontend/cheats.c).

## Nintendo 64

The N64's table is at ROM offset 0xa1ad0: 32 checksums, in the PC's order (the PC EXE still holds the N64's 29-letter
set, 1.2 file offset 0x1f1be8). Read from the code (0x80082270 checks a code, bits in the word at 0x80130B58), not tried:

- Only entries 0..28 are compared. **Entries 29, 30 and 31 can never match**: no code unlocks them.
- After entry 4 (`HALIFAX?`), the next code typed is not looked up at all: it goes to the Naboo Starfighter loader.
  `!YNGWIE!`, published as that code, is not in the table. This fits PC 1.0, where the code typed after cheat 4 is passed on
  as the ship's key (`AddCraft_LoadKoelsch`).
- `CHICKEN` is entry 25 on the N64, where it starts the AT-ST level at once and clears itself. On the PC it is entry 15, a
  face that also gives the AT-ST.
- `DEADDACK` is published as "all levels and ships". The same entry on the PC opens the levels only, and the N64 code that
  would choose the ships was not found.
- `WOMPRAT!` and `WOISTHAN` ("Wo ist Han", German for "Where is Han") were found by search. The PC's entry 27 is not
  `WOISTHAN` or any 10-letter code that starts with `WOIST`.

### The search

A search over all codes (meet in the middle on the checksum: about 120 codes give each one) found these by eye, as
`WOMPRAT!` and `WOISTHAN` were. Not tried; any code with the right checksum works the same.

| Entry | Effect | Candidate | Note |
|---|---|---|---|
| 5 | team picture ending | `BLAMEUS` | "blame us" under the team's picture; the PC's guess for its entry 16 was `BLAMEUSALL` |
| 16 | face 10 | `HARDROCK` | |
| 15 | face 9 | `SIRHISS` | |
| 12 | face 6 | `RUDIBUBI` | the PC's guess for a face was `RUDIHEAD` |
| 14 | face 8 | `TOBIASS` | the PC's guess for its face 8 was `TOBIHEAD` |
| 7 | face 1 | `ICHHELD` | German, "I hero", like `WOISTHAN` |
| 8 | face 2 | `PSYLOCK` | weaker |
| 18 | face 12 | `FLYDODGE` | weaker |
| 0 | levels 0..15 | `GAMEFLO!` | weak |

Nothing word-like turned up for entries 9, 10, 11 and 17, so four N64 face codes are still unknown.
