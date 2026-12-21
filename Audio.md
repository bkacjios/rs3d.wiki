Rogue Squadron 3D (PC 1.0) plays audio through **Factor 5 MusyX** (a 1998 PC port), a software mixer
and a DirectSound streaming backend. This document describes the data formats and algorithms as the
loader, sequencer and mixer code reads them. It is meant for the SDL3 port, which replaces only the
DirectSound backend and keeps the mixer behavior.

Addresses are in the original EXE (image base 0x400000). Names match [`annotations/functions.tsv`](https://github.com/bkacjios/rs3d/blob/main/annotations/functions.tsv).
Format checks were run against `work/extracted/DATA_OUT/files/data/sound/*` and `data/speech`.

## 1. MusyX identification: confirmed

The behavior matches MusyX in several independent places:

- **Group loader.** `Audio_LoadSoundData` (0045d2b0) calls `sndPushGroup(proj, 0x24, samp, sdir, pool)` (00596db2). The proj file holds group 0x24 with MusyX's
  macro, sample, table, keymap and layer id lists.
- **pool_SND.** It is the MusyX pool: chains of SoundMacros, tables (ADSR), keymaps and layers. Macros are
  8-byte commands, dispatched by a MusyX-numbered opcode table in `macHandle` (0059257c).
- **3D emitters.** `sndAddEmitter` (0058a6e3) forwards to `sndAddEmitterEx` with `fxId | 0x80000000`. The
  emitter flags are the MusyX ones: 1 continuous, 2 restartable, 4 pausable, 8 doppler.
- **Ids.** Object ids carry their type in bits 0xC000: 0 macro, 0x4000 keymap, 0x8000 layer. Tables use
  0xC0xx ids.
- **Songs.** `*_SNG` files are MusyX songs: 64-track table, patterns, tempo map, 384 ticks per quarter note,
  and a MIDI setup per song in the proj.
- **API surface.** sndInit/sndQuit, sndFX*, sndSeq* (including sndSeqCrossFade), sndVolume with volume
  groups 0xFA-0xFF, sndStream*, and hw*/sal hardware and mixer layers.

Calling convention: the library is MSVC `__fastcall` throughout (ECX, EDX, then stack, callee pops).
Exceptions:

- the asm pieces in 00598b60-00599d44 (C in the decompilation);
- the cdecl comparators and zero-argument functions;
- a few stdcall Win32 callbacks.

## 2. Code map

| Range | Content |
|---|---|
| 0045d431-0045d6c0 (+ 0045d2b0) | `audio.c`: data loading, group push, `_SNG` cache, listener, shutdown. 0045d2b0 is mapped to AnimSystem in the funcmap, but it is the audio data loader. |
| 0048882e-0048aeea | `SongMgr.c`: music state machine, music boxes, crossfades, jingles |
| 0048aeef-0048b3cc | `Speech.c`: game wrapper over the speech player |
| 0048b3fd-0048bd0c | `Subtitles.c`: speech queue, music ducking, subtitles |
| 0048ccf2-0048ce2c | `TextResource.c`: `*_TXT` string tables |
| 0058a6e3-0058b98a | MusyX snd3d: emitters, listeners, continuous-emitter group limiter |
| 0058b990-0058bad4 | malloc/free wrappers, rand, sin, tempo |
| 0058bb0f-0058c6e9 | MusyX inp: MIDI controller tables, controller routing |
| 0058c705-0058d7f9 | MusyX data: sorted tables for macros, sdir, keymaps, layers, curves, fx |
| 0058d82c-0058dfae | voice ids (vid), voice allocation and blocking |
| 0058dfe8-0058f878 | synth and synth API: macStart, synthStartSound, sndFXStart, sndFX* controllers, key-off |
| 0058f8af-0059257c | SoundMacro command handlers and `macHandle` |
| 00592e45-00593db0 | silence, 32 volume groups, sndVolume, sndOutputMode, synthInit, sndInit, sndQuit |
| 00593de0-005969d1, 0059710b-00597258 | sequencer (seq.c) and `sndSeqPlayEx` / `sndSeqPlay` (the last two are misfiled under dsound) |
| 00596a46-005970c5 | `sndPushGroup` / `sndPopGroup` |
| 00597280-0059824f | DirectSound driver ("DirectSound, V2.0 (Nov 10 1998)") |
| 00598314-0059878c | hw layer: init, exit, lock, voice wrappers |
| 005987a0-00598b3f | 3D vector and matrix math |
| 00598b60-00598c7e | pitch helpers (asm) |
| 00598cd9-00599d44 | "engine 0": x87 asm mixer. **Dead code**: `hwdInit` always selects engine 1. |
| 00599dc0-0059a1db | MusyX streams |
| 0059a230-0059ab30 | `hwd*`: dispatch to engine 0 or 1 |
| 0059ab6c-0059cdd5 | "engine 1" (`sal*`): C plus MMX software mixer; this is the live engine |
| 0059d0b0-0059dbf4 | `SpeechPlayer_*`: 8 speech slots over MusyX streams (game code) |
| 005bc440-005bef4b | GSM 06.10 decoder (derived from libgsm) and MORT stream reader |
| 0059dc10-0059dc50 | MSVC CRT `_fpmath` (misattributed) |

Not audio despite the funcmap:

- `sfx_holger.c`, `sfx_jens.c` and `sfx_obj.c` are visual special effects (debris, trails, glows, wakes,
  detached parts).
- In `TextResource.c`, 0048c8db and 0048c9b0 are texture animation, and 0048ce80 is the tow-cable
  leg finder.

## 3. Sound data files

All files are little-endian except `data/speech`. Groups and pool objects are chained by size fields.

### 3.1 proj_SND (project: groups)

proj_SND is a chain of groups (27 in this game). Each group starts with this header:

| off | type | field |
|---|---|---|
| 0x00 | u32 | size of the group. Add it to reach the next group. 0xFFFFFFFF ends the chain. |
| 0x04 | u16 | groupId |
| 0x06 | u16 | type: 1 = sfx group (only group 0x24), 0 = song group |
| 0x08 | u32 | macro id list (u16, ends with 0xFFFF) |
| 0x0C | u32 | sample id list |
| 0x10 | u32 | table id list (0xC0xx) |
| 0x14 | u32 | keymap id list (0x40xx) |
| 0x18 | u32 | layer id list (0x80xx) |
| 0x1C | u32 | type 1: sfx table. type 0: normal page table. |
| 0x20 | u32 | type 0 only: drum page table (MIDI channel 9) |
| 0x24 | u32 | type 0 only: MIDI setup list |

All offsets at +0x08 and later are **relative to group+8**.

**SFX table.** It starts with `u16 count, u16 pad`, then `count` entries of 12 bytes:

| off | field | values in this game |
|---|---|---|
| +0 | u16 fxId | |
| +2 | u16 macroId | |
| +4 | u8 maxVoices | 1-4 |
| +5 | u8 priority | |
| +6 | u8 volume | 127 |
| +7 | u8 pan | 64 |
| +8 | u8 key | 60 |
| +9 | u8 pad[3] | |

**Page entry.** 8 bytes, ending with an all-0xFF entry (the test is `program == 0xFF`):

| off | field |
|---|---|
| +0 | u16 objectId (macro, keymap or layer) |
| +2 | u8 priority |
| +3 | u8 maxVoices |
| +4 | u8 defaultChannel (0xFF = none) |
| +5 | u8 program |
| +6 | u16 pad |

`seqStartPlay` pre-assigns every entry whose defaultChannel is not 0xFF.

**MIDI setup.** 0x84 bytes:

- `u16 songId, u16 pad`;
- then 16 channels of `{u8 program, u8 volume (CC7), u8 pan (CC10), u8 reverb (CC91), u8 chorus (CC93), u8 pad[3]}`.

The list ends with songId 0xFFFF. `sndSeqPlayEx` looks the setup up by songId, in song groups only.

### 3.2 pool_SND (sound objects)

The header is 4 absolute u32 offsets: macros, tables, keymaps, layers. Each points to a chain of
`{u32 size, u16 id, u16 pad, data...}` objects. A size of 0xFFFFFFFF ends the chain.

**Macro** (349 in this game). The data is a list of 8-byte commands `{u32 w0, u32 w1}`:

- The opcode is `w0 & 0x7F`; the list ends with opcode 0.
- Parameter bytes: `b1 = w0>>8`, `b2 = w0>>16`, `b3 = w0>>24`.
- Jump commands take the target macro from `w0>>16` and the step index from `w1 & 0xFFFF`.
- Timed commands: `w1>>16` is the time, and `w1` bit 8 selects ms (otherwise ticks). The internal time unit is ms<<8.

**Tables** (46). Every table in this game is a 16-byte ADSR record:

- fields `{u16 attackMs, u16 decayMs, u16 sustain (4.12, 0x1000 = 1.0), u16 releaseMs}`;
- 35 of the 46 tables have release 0xDBDA, which looks like a tool default;
- this game has no curve tables (the u8[128] curves that SCALEVOLUME/ENVELOPE could use).

**Keymap** (3). 128 entries of 8 bytes: `{u16 objectId (0xFFFF none), s8 transpose, u8 pan (bit7 = 0x80 special), s8 prioOffset, pad[3]}`.

**Layer** (67). `u32 count`, then 12-byte entries:

| off | field |
|---|---|
| +0 | u16 objectId |
| +2 | u8 keyLo |
| +3 | u8 keyHi |
| +4 | s8 transpose |
| +5 | u8 volume |
| +6 | s8 prioOffset |
| +7 | u8 span |
| +8 | u8 pan |
| +9 | pad[3] |

The layer and keymap field names are partly inferred and marked [?] in the types.

### 3.3 SoundMacro opcodes (`macHandle` 0059257c)

The dispatch is `idx = byte[00592df4 + op]`, then `jmp [00592d30 + idx*4]`. Opcodes above 0x50 or
unassigned are skipped as no-ops. A handler is `u8 h(SYNTH_VOICE* v /*ECX*/, MAC_CMD* cmd /*EDX*/)`:
0 continues with the next command, non-zero yields until the next tick.

| op | name | meaning |
|---|---|---|
| 00 | END | free the voice |
| 01 | STOP | return to the saved GOTO return address if there is one, else END |
| 02 | SPLITKEY | goto (macro, step) if `b1 <= key` |
| 03 | SPLITVEL | same test on `b1 <= velocity` |
| 04 | WAIT | b1 bit0 = until key-off; b2 bit0 = random 0..t; b3 bit0 = until sample end; t = 0xFFFF waits forever |
| 05 | LOOP | count `w1>>16`, target step `w1 & 0xFFFF`; b1 bit0 aborts on key-off |
| 06 | GOTO | saves one return level |
| 07 | WAIT_MS | WAIT with the time forced to ms |
| 08 | PLAYMACRO | start a child voice |
| 09 | SENDKEYOFF | key-off a voice |
| 0A | SPLITMOD | same test on the mod wheel |
| 0B | PIANOPAN | pan from key distance |
| 0C | SETADSR | apply the ADSR table `w0>>8` |
| 0D | SCALEVOLUME | |
| 0E | PANNING | pan slide |
| 0F | ENVELOPE | volume slide |
| 10 | STARTSAMPLE | sample id `w0>>8`; b3 = offset mode; w1 = offset |
| 11 | STOPSAMPLE | |
| 12 | KEYOFF | |
| 13 | SPLITRND | |
| 17 | RNDNOTE | |
| 18 | ADDNOTE | |
| 19 | SETNOTE | |
| 1A | LASTNOTE | |
| 1B | PORTAMENTO | |
| 1C | VIBRATO | |
| 1D, 1E | PITCHSWEEP1, PITCHSWEEP2 | |
| 1F | SETPITCH | in Hz |
| 28 | TRAP_KEYOFF | |
| 29 | UNTRAP_KEYOFF | |
| 30 | ADDAGECOUNT | |
| 31 | SETAGECOUNT | |
| 32 | SENDFLAG | |
| 33 | PITCHWHEELR | pitch-wheel range |
| 34 | ? | sets voice flag 0x40000 |
| 35 | ? | sets voice flag 0x20000 |
| 36 | SETPRIORITY | |
| 37 | ADDPRIORITY | |
| 38 | AGECNTSPEED | |
| 40-46 | *_SELECT | controller routing for volume, pan, pitch wheel, mod wheel, pedal, portamento, reverb |
| 50 | SETUP_LFO | |

Original quirks to keep:

- Opcode 0x45 sets the same flag bit as 0x44.
- PORTAMENTO "on" assigns `flags = 0x1800`, which overwrites all other voice flags.

### 3.4 sdir_SND (sample directory)

sdir_SND is a list of 24-byte records (179 in this game). It ends with a u16 0xFFFF.

| off | field |
|---|---|
| +0x00 | u16 sampleId |
| +0x02 | u16 pad (0) |
| +0x04 | u32 offset in samp_SND, in bytes (8-aligned) |
| +0x08 | u32 bits 0-23 = sample rate in Hz, bits 24-31 = base MIDI key |
| +0x0C | u32 bits 0-23 = number of samples, bits 24-31 = format (0 in every record) |
| +0x10 | u32 loopStart, in samples (non-zero even when the sample does not loop) |
| +0x14 | u32 loopLength, in samples (0 = no loop; 83 of 179 samples loop) |

The loader calls `dataInsertSDir(id, &rec[+8], sampBase + offset)`. The table holds at most 256
entries, sorted by id. The default info word is `0x40005622` (22050 Hz, key 64).

### 3.5 samp_SND and the sample codec

**samp_SND is raw signed 16-bit little-endian mono PCM. There is no ADPCM in this game.**

Evidence:

- Each record's offset gap is between `numSamples*2` and `numSamples*2 + 64` for all 179 records, and the
  last sample ends at byte 9783610 of 9783626.
- The hw layer computes `addr + start*2` and `addr + loopStart*2` (`hwdSetupSample` 0059a3bc).
- Every one of the six mixer kernels fetches s16 values (`fild word`, `movsx`, or MMX `movq` of 4 s16) and
  advances 2 bytes per sample.
- No code anywhere reads coefficient, predictor or step tables or decodes nibbles.
- The format byte (+0x0C bits 24-31) is copied into the sample info, but nothing tests it.

The high entropy of the file (7.6 bits/byte) is simply that of PCM.

The only compressed audio in the game is speech (GSM 06.10, see section 6). Front-end UI sounds are
LucasArts SMUSH `.SAD` files, handled by the INSANE runtime.

### 3.6 `*_SNG` songs (sequencer, 84 files verified)

All offsets are relative to the start of the song. The header is 6 u32:

| off | field |
|---|---|
| 0x00 | track table: u32[64] offsets (0 = unused track) |
| 0x04 | pattern table: u32[nPatterns] offsets |
| 0x08 | channel map: u8[64], track to MIDI channel |
| 0x0C | tempo table: `{u32 tick, u32 bpm}` pairs, ending with tick 0xFFFFFFFF. The entry at tick 0 overrides the initial bpm. |
| 0x10 | initial bpm |
| 0x14 | loop-start tick |

**Track entry.** 12 bytes:

| off | field |
|---|---|
| +0 | u32 tick |
| +4 | u8 program (0xFF = no change) |
| +5 | u8 volume CC7 (0xFF = no change) |
| +6 | u16 pad |
| +8 | u16 pattern |
| +0xA | s8 transpose (for a loop entry: low byte of the u16 loop target) |
| +0xB | s8 velocityAdd |

The pattern field at +8 means:

- **0xFFFF**: end of track.
- **0xFFFE**: loop. Unless the sequence has noLoop set:
  - the cursor jumps to entry `u16 at +0xA`, and `trackClock = loopStartTick`;
  - the first track to loop in a tick also rewinds the tempo table and increments loopCount.
- **Anything else**: start pattern N. It replaces the track's current pattern; there is one pattern state per track.

**Pattern.** A 3-u32 header: `8`, then the pitch-wheel stream offset and the mod-wheel stream offset
(song-relative, 0 = none). Events of 8 bytes follow: `{u32 tick (pattern-relative), u16 duration, u8 b6, u8 b7}`.

| b6 | b7 | event |
|---|---|---|
| 0xFF | 0xFF | end of pattern |
| bit7 set | 0 | program change, program `b6 & 0x7F` |
| bit7 set | 1 | controller 0x82 = `b6 & 0x7F` [?] |
| bit7 set | bit7 set | controller `b7 & 0x7F` = `b6 & 0x7F` (see below for CC104) |
| other | other | note |

Notes:

- The note is played as `key = clamp(b6 + transpose)` and `vel = clamp(b7 + velAdd)`.
- Key-off comes at `event.tick + duration`.
- Notes play only if the track is enabled and its channel has a program.

Controller 104 (0x68) is a sync marker: it releases a crossfade that waits for it (flag 4) and is otherwise
ignored.

**Wheel streams.** A sequence of (time delta, value delta) pairs, ending with the bytes `80 00`:

- Time: 1 byte if < 0x80, else `((b0 & 0x7F) << 8) | b1`.
- Value: 1 byte, 7-bit signed; or 2 bytes, 15-bit signed big-endian when bit 7 of the first byte is set.
- Pitch values accumulate from 0x2000 and are sent as controllers 0x80/0x81. Mod values accumulate from 0
  and are sent as CC1/CC33.

**Timing.** There are 384 ticks per quarter note. One sequencer update happens per mixer chunk
(section 5.1). The tick step in 16.16 is:

`(bpm*0x600/0xF0) * ((chunkFrames<<16)/rate) * speed(8.8) >> 8`

The lookahead is half a step. Each of the following has its own 16.16 clock, all advanced by the same step:

- the tempo clock;
- each track;
- each pattern;
- each note.

**Runtime.**

- There are 8 `SEQ_INSTANCE` slots (0xEF8 bytes each) at 007c3be0. A seqId is a 31-bit counter; bit 31 marks a
  crossfade that has not started yet.
- The default volume group of slot i is 0x17 + i.
- `SND_PLAYPARA` flags:
  - 1: track mask;
  - 2: speed;
  - 4: volume and fade;
  - 8: track-to-volume-group map;
  - 0x10: start paused.
- `SND_CROSSFADE` (0x28 bytes) flags:
  - 1: pause the old song;
  - 2: continue seqId2;
  - 4: wait for CC104;
  - 8: start paused;
  - 0x10: mute;
  - 0x20: speed;
  - 0x40: mute the old song;
  - 0x80: mute the new song after it starts.

## 4. Synth, voices and controllers

### Voices

- There are 64 `SYNTH_VOICE` records (0x17C bytes each) at 007d1f80. The voice count is clamped to 64 by
  `sndInit`, and music and sfx voices are reserved separately.
- The internal voice id is `macroId<<16 | key<<8 | voiceIndex`. Public ids come from a separate counter and a
  16-byte node list. Voices started together are chained.
- `voiceAllocate` takes a free voice, or steals by priority and age.
- `synthStartSound` dispatches on the id type: a macro is started directly; a keymap applies the entry's
  transpose and pan; a layer starts each layer whose key range matches, with its transpose, volume and pan.

### Controllers

- Controller values are bytes, 0x86 per channel. FX voices use set 0xFF, a table of 64 voices x 0x86
  controllers. MIDI uses 8 sets x 16 channels x 0x86.
- 14-bit read rules:
  - controllers below 0x40 combine MSB and LSB;
  - 0x80/0x81 are pitch bend;
  - 0x40-0x45 are switches.
- A voice has 9 controller destinations (volume, pan, surround pan, doppler, pitch bend, modulation,
  pedal, reverb...). Each combines up to 4 sources (set, add or multiply, with an 8.8 scale).
- This build has one API function per controller rather than a generic `sndFXCtrl`: `sndFXVolume` (7),
  `sndFXPanning` (10), `sndFXSurroundPanning` (0x83), `sndFXDoppler` (0x84/85), `sndFXPitchBend`,
  `sndFXModulation`, `sndFXPedal`, `sndFXReverb`.

### Volume groups

There are 32 groups at 007d7e80, 0x28 bytes each. Each has two fade layers, a volume and a duck, both
16.16 with 0x7F0000 = full.

| group | role |
|---|---|
| 0x15 | master music |
| 0x16 | master sfx |
| 0x17-0x1E | sequencer slots |
| 31 | type 1 |

`sndVolume(vol, timeMs, selector)` picks groups by selector:

| selector | groups |
|---|---|
| 0xFF | types 0 and 1 (music and sfx) |
| 0xFE | type 1 (sfx) |
| 0xFD | type 0 (music) |
| 0xFC | types 2 and 3 |
| 0xFB | type 3 |
| 0xFA | type 2 |

When a fade ends, its end action runs: 1 seqStop, 2 seqPause, 3 seqMute.

### Per-voice volume

```
v = (((voiceVol>>7) * (grp.vol2>>16) >> 7) * (grp.vol>>16) >> 7) * (master[sfx ? 0x16 : 0x15].vol >> 16)
```

- Voices on a MIDI channel also scale by CC7.
- Pan = voice pan + (CC10 - 64).
- Mono output mode (`sndOutputMode(1)`) forces pan 0x40 and span 0.
- The result goes to `hwSetVolume(voice, vol, pan, span, reverb)`.

### Pitch

- Frequency: `freq = (rate * T[key - baseKey]) >> 20`, where T holds 2^(n/12) in 12.20 fixed point, with
  separate up and down tables at 0063f510 and 0063f710.
- Hardware step: `step4.12 = ((freq<<13)/outRate + 1) >> 1`, clamped to 0x4000 (4x).
- Pitch bend uses 768 steps per octave.
- The detune-up constant is 0x10D390 (x1.05165), slightly off 2^(1/12). Keep it as found.

### 3D (snd3d)

**Emitter volume.** It is summed over all listeners. With `d = dist/maxDis`, counted only when dist <= maxDis:

`vol += ((1 - (comp*d^2 + (1-comp)*d)) * (maxVol - minVol) + minVol) * listener.vol`

**Pan and span.** They come from the emitter position in listener space:

- pan = `(1+x)*64` on CC10;
- span = z / frontDis (z >= 0) or z / backDis, clamped to ±1, sent as `(1-span)*64` on controller 0x83.

**Doppler.** Computed when emitter flag 8 or listener flag 1 is set, and only when the relative speed is
positive:

- positions are predicted 1/60 s ahead to decide whether the emitter approaches or recedes;
- the factor is `c/(c ± v)`, where c is the listener's sound speed;
- it is sent as `factor*8192` on controllers 0x84/0x85.

**Continuous emitters.**

- They are limited per groupId (32 groups, up to 32 start requests per frame).
- A pending start replaces the quietest running voice when it is louder by more than 0.08.
- A 20-frame hysteresis applies unless the difference is more than 0.15.
- New emitters fade in at +0.3 per frame.

The game uses one listener at 0064ad58. The only `sndAddEmitter` call found in the game-side range is the
level 0xD ground strikes, called with `(NULL, pos, 0, 18.0, 0.5, 0, fx 0x7D, 90, 20)`.

## 5. Output path

### 5.1 Pump (DirectSound backend, to be replaced by SDL3)

- `sndInit(rate, voices, musicVoices, sfxVoices, 1, cfg+0x24, cfg+0x28, hwnd)` (00593c34) calls `hwInit`,
  which calls `ds_InitDirectSound`, then `hw_InitMixer`.
- The chunk size is `g_hwChunkFrames = (rate/50) & ~15`: 208 frames at 11025 Hz, 432 at 22050 and 880 at
  44100 (about 20 ms).

**Original buffering.**

- An exclusive cooperative level.
- A 2 s secondary buffer (8 s on NT), plus a mirror buffer of the same size.
- A write-ahead of 340 ms (680 ms on NT).
- A 40 ms wake-up. Position notification is set up incorrectly (frame positions are passed where
  DirectSound expects bytes, and the buffer lacks the notify flag), so the backend usually falls back to a
  40 ms `timeSetEvent`.

`ds_MixTick` (0059756e) runs once per wake, holding the mixer semaphore:

1. Call `s3dHandle` (0058b1a1).
2. Then, for each whole chunk:
   1. `00599fbb` (stream loop guards)
   2. `005953e5` (sequencer)
   3. `00591484` (synth and macros)
   4. `salMix` (0059a230)
   5. `00599df6` (stream callbacks)
3. Copy the mixed chunks into the secondary buffer.

`hwDisableIrq` / `hwEnableIrq` (00598530 / 0059855b) are a recursive lock on the same semaphore. Its
count is global, not per thread. Every API call takes this lock.

**SDL3 port.**

- Open `SDL_AUDIO_S16`, 2 channels, at the configured rate.
- Mix only whole chunks of `g_hwChunkFrames` frames, in the order above, under one recursive mutex.
  Song tempo and macro timing depend on the chunk length.
- Queue the chunks in an `SDL_AudioStream` get-callback, or from a pump thread that keeps about 100 ms
  queued.
- Map pause, suspend/reinit and exit onto pausing, re-opening and destroying the stream.
- Fill `g_hwInfo` (007de700) with the rate, stereo=1, bits=16, a device name and the version string.

### 5.2 Mixer (engine 1, `sal*`)

The output is always interleaved s16 stereo: left from the bus at 007c1628, right from 007c1624. There
are 64 `SAL_VOICE` records at 007bfa20.

**Quality** comes from `hwInit`'s last argument, `& 3`:

| q | kernel | resampling | buses |
|---|---|---|---|
| 0, CPU has MMX | `salMixVoiceMMX` (0059b9c9) | 4-tap, 64 phases, Q15 integer | R, L, surround, aux; s16 saturating |
| 0, no MMX | `salMixVoiceQ0` | 4-tap float | R, L, surround, aux |
| 1 | `salMixVoiceQ1` | 4-tap float | R, L |
| 2 | `salMixVoiceQ2` | none: takes `s[p+1]` | R, L, surround, aux |
| 3 | `salMixVoiceQ3` | none | R, L |

The game's `-s` option ("4ch/2ch, interpolated or not") selects among these.

**Per tick** (n = chunk frames):

1. `tickMs16 = ((n<<16)/rate) * 1000`, computed with integer operations in that order.
2. Bus init, for each frame i:
   - `R[i] = dc[0] - surPrev[i]`
   - `L[i] = dc[1] + surPrev[i]`
   - `sur[i] = dc[2]`
   - `aux[i] = dc[3]`

   The surround bus from the **previous** tick is folded in as +S on the left and -S on the right
   (Pro Logic style), so it arrives about one chunk late.
3. For each active voice:
   1. Run the ADSR update.
   2. Compute the target gains `gain[k](s16) * envLevel`. On the first tick after a start, the current
      gains are set straight to the targets.
   3. Ramp the gains linearly across the tick; the gain changes once every 4 frames.
   4. Set up the loop:
      - With no loop, or a key-off with a sustain loop already passed: `wrapAt = end + 8`,
        `wrapTo = end`. The voice is switched off after this tick if `end <= pos + n`. That test uses n,
        not n*pitch.
      - Otherwise: `wrapAt = loopStart + loopLen`, `wrapTo = loopStart`.
   5. Mix each output frame:
      - `phase = frac >> 26`
      - `x = Σ_{j=0..3} s[p+j] * C[phase][j] / 32768`
      - `bus_k += x * g_k`
      - `frac += pitch<<16` with carry; `p += (pitch>>16) + carry`
      - if `p >= wrapAt` then `p += wrapTo - wrapAt`

      Quirk: the interpolation taps read past `wrapAt` without wrapping. Only streams get 4 guard samples.
   6. Store the last `x*g` per bus for declick.
4. Declick:
   - When a voice is stopped (`hwStop`), its last output per bus is added to `dc[k]`.
   - Every tick, `dc[k] = rint(dc[k]*0.97)` (MMX: `dc*0xF850 >> 16`). Quirk: |dc| <= 16 never decays.
5. Convert float to s16 by rounding to nearest even (`fistp`), clamping |x| > 32767.0. The MMX buses are
   already s16.
6. The aux bus is written to a ring that nothing reads. **There is no reverb in the live engine.**

**Volume and pan** (`salCalcVolume`). Inputs are 16.16, range 0..0x7F0000:

- `V = lerp(volTab[vol>>16], volTab[(vol>>16)+1], frac)`. volTab is the table at 0064135c (appendix A).
- `F(p) = lerp(P[p>>22], P[(p>>22)+1], (p & 0x3FFFFF)/2^22)`, with `P = {0, 0.7079, 1.0}`.
- `surround = V * F(span) * 0.7079`
- `front = V * F(0x7F0000 - span)`
- If `pan == 0x800000`: `L = front*0.7079`, `R = -front*0.7079` (antiphase).
- Otherwise: `R = front * F(pan)`, `L = front * F(0x7F0000 - pan)`.
- `aux = V(auxVol) * 0.7079`.
- Each gain is stored as an s16, `round(g*32767)`.

**ADSR** (`salEnvUpdate`, once per tick, linear, in ms):

- Attack: `level = t/A`.
- Decay: `level = 1 + (S - 1) * t/D`.
- Sustain: `level = S` while the key is on.
- Release: starts from the current level on key-off; `level = from * (1 - t/R)`. At the end, the voice is
  deactivated.
- Defaults when no SETADSR has run: A = 0, D = 0, S = 1.0, R = 40 ms.

**Pitch.** `pitch = round(freq*4096/outRate)` (4.12), stored as 16.16 and capped at 4x.

**Engine 0** (00598cd9-00599d44, x87 asm in the original) is unreachable because `hwdInit` always selects
engine 1. It has:

- 64 voices of 0x54 bytes and float stereo buses (dry, plus aux/reverb);
- linear interpolation or drop-sample;
- per-sample ADSR ramps and declick `dc*0.98`;
- an uninitialised multi-tap reverb;
- 16-bit stereo or 8-bit output. The 8-bit stereo mode lacks the +0x80 bias.

The port does not need it.

### 5.3 Streams

`sndStreamAlloc(prio, buf, n, freq, vol, pan, span, aux, cb, user)` creates a looping voice over `buf[0..n)`.

- Before each mix, `buf[0..3]` is copied to `buf[n..n+3]`, so the buffer needs `n*2 + 8` bytes.
- After the mix, the callback receives the consumed region(s):
  - `cb(buf+last, cur-last, 0, 0, user)`, or
  - on wrap, `cb(buf+last, n-last, buf, cur, user)`.

## 6. Speech (`data/speech`)

The speech bank is **big-endian**:

- `u32 count` (546);
- then `u32 entry[count]`. Bits 0-23 are the byte offset; a non-zero top byte means 16000 Hz, zero means
  8000 Hz (440 entries at 8 kHz, 106 at 16 kHz). Entry 0 is a one-frame silent stub.

`g_speechSampleMap` (005fbd10, s16[756]) maps game speech ids 0..0x2F3 to entries. The same entry index
selects the `voice_TXT` subtitle.

### MORT stream

Each entry is a MORT stream with a 12-byte big-endian header: `'MORT'`, `u16 numFrames`,
`u16 sampleRate`, `u32 sizeInDwords` (low 24 bits, header included).

The bitstream is made of 32-bit words stored big-endian. Bits are consumed **LSB first** within each
word, starting at bit 96. Frames work like this:

- When no run is active, read 1 bit:
  - 0: voiced run of `7 bits + 1` frames;
  - 1: silent run of `4 bits + 1` frames.
- **Silent frame**: 160 zero samples. It reads no bits and leaves the decoder state untouched.
- **Voiced frame**: 260 bits of standard GSM 06.10 parameters:
  - LARc: 6, 6, 5, 5, 4, 4, 3, 3 bits;
  - then 4 subframes of Nc 7, bc 2, Mc 2, xmaxc 6, xMc 13 x 3 bits.

  The frame decodes to 160 s16 samples.

### Decoder

The decoder (005bc440-005bef4b) follows the structure of the libgsm `Gsm_Decoder`:

- LAR decoding with the MIC/B/INVA tables, interpolated over 13/14/13/120 samples, then reflection
  coefficients;
- short-term lattice synthesis using **plain integer adds (no saturation)**;
- RPE inverse quantisation and LTP with gains QLB {3277, 11469, 21299, 32767} (table at 00645a00); Nc outside
  40..120 keeps the previous lag;
- de-emphasis `msr = x + round(msr*28180 >> 15)`;
- output `sat16(msr*2) & 0xFFF8`.

16 kHz entries use the same decoder and are simply played at 16 kHz. An unused libgsm 33-byte-frame
unpacker is present at 005bd3bb.

**Port note.** Use upstream libgsm's decoder, with a custom bit reader for the frame layout above. If
bit-exact output matters, apply the non-saturating lattice adds.

### Playback (`SpeechPlayer_*`, 0059d0b0)

- 8 slots. Each slot's buffer is `ceil(rate*8/30/160)*160` samples: 2240 at 8 kHz, 4320 at 16 kHz.
- A 10 ms HAL timer (registered with 0057c700) pumps 1 KB of input into a 4 KB ring and decodes up to 2
  frames per tick into the stream buffer.
- When the buffer is full minus 320 samples, the MusyX stream starts.
- After the last frame, one buffer length of silence plays, then the stream and the buffer are freed.
- `SpeechPlayer_GetProgress` returns samplesPlayed/rate; subtitles use it for timing.

### Ducking (`Subtitles.c`)

- A queued line with the duck flag ducks music with `sndVolumeDuck(70, 600 ms, 0xFD)` and sfx with
  `sndVolumeDuck(90, 600 ms, 0xFE)`.
- After the queue has been empty and silent for 2 s, both return to 127 over 300 ms.

## 7. Music control (`SongMgr.c`)

**Tables.**

- `g_songNameTable` (005f4e50) maps songId to `sound/<name>_SNG`. Song 0x1D (`c2l5_spc01`) has no
  entry, although the file exists, so loading it would assert.
- `g_songTable` (005fb4d0) holds `{s16 group, u16 songId, u8 volume, u8 priority}` per song.
- `g_levelSongId` (005fb600) gives each level's default song.

**Jingles.** Group 0x1D holds jingle01/02/03/08 plus level-specific jingles. Group 0x1E holds cut_jing1.

**Music boxes** (level objects) choose between Enter, Choice1 (on a game-flag condition), Fallback and
Leave songs. They use a loop count or a delay, and an 8-deep push/pop stack to return to earlier music.

**Switching** uses `sndSeqCrossFade`:

- The old song is stopped, paused (flag 1) or muted (flag 0x40) into an 8-entry cache.
- A cached song is resumed with flag 2.
- The new song's volume comes from the song table and is applied to group 0xFD with `sndVolume`.

**Quirk.** `SongMgr_FindSongIndex` uses `&&`, so it stops at the first entry that matches either the group
or the song.

## 8. Text tables (`*_TXT`, `TextResource.c`)

The header is `u16 numLanguages (5), u16 numStrings, u32 langOffset[6]`. Each language section holds
`u16 strOffset[numStrings]` (relative to the section start) followed by the encrypted strings.

**Cipher.** `plain[i] = cipher[i] ^ cipher[i-1]`, where the byte before the first one counts as **0xF5**.

| file | chain | decryption |
|---|---|---|
| game_TXT, front_TXT | one chain over a section's whole string area | the whole section, once at load |
| voice_TXT | key resets to 0xF5 for every string | on demand, into a 384-byte buffer, a-z upper-cased |

- Language 0 (English) strings start with a `\KEY\` prefix, which the game strips.
- Language order: EN, DE, FR, IT, ES.

## Appendix A: volume table (0064135c; identical copy at 00641118), index 0..127

```
0.000000 0.000031 0.000153 0.000397 0.000702 0.001129 0.001648 0.002228 0.002930 0.003723 0.004608 0.005585 0.006653 0.007843 0.009125 0.010498
0.011963 0.013550 0.015198 0.016999 0.018860 0.020844 0.022919 0.025117 0.027406 0.029817 0.032319 0.034944 0.037660 0.040468 0.043428 0.046480
0.049623 0.052889 0.056276 0.059786 0.063387 0.067110 0.070956 0.074923 0.078982 0.083163 0.087466 0.091922 0.096469 0.101138 0.105930 0.110843
0.115879 0.121036 0.126347 0.131748 0.137303 0.142979 0.148778 0.154729 0.160772 0.166997 0.173315 0.179785 0.186407 0.193121 0.200018 0.207007
0.214179 0.221473 0.228919 0.236488 0.244209 0.252083 0.260079 0.268258 0.276559 0.285012 0.293649 0.302408 0.311319 0.320383 0.329600 0.339000
0.348521 0.358226 0.368084 0.378094 0.388287 0.398633 0.409131 0.419813 0.430647 0.441664 0.452864 0.464217 0.475753 0.487442 0.499313 0.511399
0.523606 0.536027 0.548631 0.561419 0.574389 0.587542 0.600879 0.614399 0.628132 0.642018 0.656148 0.670431 0.684927 0.699637 0.714530 0.729637
0.744926 0.760430 0.776147 0.792077 0.808191 0.824549 0.841090 0.857845 0.874844 0.892056 0.909452 0.927122 0.945006 0.963073 0.981414 1.000000
```
The values are rounded to 6 decimals; read the exact float32 values from the EXE. The curve is not a plain square law.

## Appendix B: 4-tap interpolation kernel (00641574), 64 phases x {s[p], s[p+1], s[p+2], s[p+3]}, Q15

The table is symmetric: phase 63-k is phase k with its taps reversed. Phases 0-31:
```
{3129,26285,3398,-33} {2873,26262,3679,-40} {2628,26217,3971,-48} {2394,26150,4276,-56}
{2173,26061,4592,-65} {1963,25950,4920,-74} {1764,25817,5260,-84} {1576,25663,5611,-95}
{1399,25487,5974,-106} {1233,25291,6347,-118} {1077,25075,6732,-130} {932,24838,7127,-143}
{796,24583,7532,-156} {671,24309,7947,-170} {554,24016,8371,-184} {446,23706,8804,-198}
{347,23379,9246,-212} {257,23036,9696,-226} {174,22678,10153,-240} {99,22304,10618,-254}
{31,21917,11088,-268} {-30,21517,11564,-280} {-84,21104,12045,-293} {-132,20679,12531,-304}
{-173,20244,13020,-314} {-210,19799,13512,-323} {-241,19345,14006,-330} {-267,18882,14501,-336}
{-289,18413,14997,-340} {-306,17937,15493,-341} {-320,17456,15988,-340} {-330,16970,16480,-337}
```
The float path uses the same table divided by 32768 (floats at 007bf220).

## Port notes
Sources: MusyX data module (src/musyx/data.c), group push/pop (group.c), sal mixer control + envelope + per-tick driver salMix (sal.c), SongMgr state machine (src/main/SongMgr.c). For an SDL3 port these are the contract: salMix(numSamples, out) renders s16 stereo from 4 float/int buses; surround folds into L/R one tick late; aux bus is discarded; envelope is linear ADSR in 16.16 ms; the MMX and float mixing kernels (salMixVoiceMMX, Q0-Q3), salBusInitMMX, salOutMMX and salOutFloat are ported too (src/musyx/sal_mix.c, assembler for the kernels; 4-tap Q15 interpolation, table 00641574).
