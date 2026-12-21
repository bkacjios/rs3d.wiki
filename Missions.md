## Script table

`0x005E8738` holds 20 entries of 16 bytes, one per level index (`g_CurrentLevel`): `{init, start, end, update}`
(`MissionScript` in [`types/40_mission.h`](https://github.com/bkacjios/rs3d/blob/main/types/40_mission.h)). `Level_CallInit/Start/End/Update` (0x0040AB20/33/46/59) dispatch through it.

| index | level | | index | level |
|---|---|---|---|---|
| 0 | MosEisley | | 10 | Taloraan |
| 1 | Barkhesh | | 11 | Fest |
| 2 | Nonnah | | 12 | Chandrila |
| 3 | Corellia | | 13 | Sullust |
| 4 | GerrardV | | 14 | MoffSeerdon |
| 5 | JadeMoon | | 15 | Calamari |
| 6 | ConstructionYards | | 16 | Bonus1 (Tatooine Beggar's Canyon race, c5_l1) |
| 7 | KileII | | 19 | Unused (four 7-byte stubs; lv_j is the developer test level `level_default`) |
| 8 | Kessel1 (both 8 and 9 are named "Kessel" in the text table; lv_8 = c2_l5, train and gun turrets) | 17 | Bonus2 (Death Star trench run, c5_l2) |
| 9 | Kessel2 (lv_9 = c2_l6, fuel/power and bunkers) | 18 | Bonus3 (Battle of Hoth, c5_l3) |

* `init` clears the per-level state variables (0x00653A58..0x00653BD8, named `g_<Level>_Var<offset>`; four are f32 timers), sets
  flags/counters and registers events. Called once at level load.
* `start` is nearly always a `return 0` stub.
* `end` computes the result: `Script_SetByte7041de(n - counters)` style bonus/score bytes.
* `update(dt)` runs every frame: win/lose checks, dialogue triggers, timers.

## Event model

* `Script_AddEvent(fn, flag, flagState, counter, value)` (`GameEvents_Add`, 0x00469D9D): `fn` runs once when game flag
  `flag` == `flagState` and counter `counter` >= `value`. A flag or counter of 0 means no condition. Flags and counters are
  numbered 1..0x80 (flags at 0x0070547F, counters at 0x0070525C).
* `Script_AddDeferredCall(fn, delay)` runs `fn` after `delay` seconds (48 slots at 0x0064AF20). The delay is an f32.
* Callbacks are named `Mission_<Level>_<Init|Start|End|Update>` for the table slots and `Mission_<Level>_<verbs>` for
  triggers, built from the `Script_*` calls they make (`Say<id>`, `Bonus<n>`, `Objective<n>`, `Cutscene...`, `Win`, `Fail`).
* Objective and bonus bits: `Script_SetObjectiveBit`, `Script_SetBonusBit`. Win/lose: `Script_FailMission` / `Script_WinMission`.
* Actors in the level file can set flags and counters themselves (see below), which is what fires most events.

## Level actors

A level file lists actor records: `u16 type` at +0, the created object id is written back at +6. `Actor_Spawn` (0x004C0CB6)
maps type to handler, object flags and list priority:

| types | object |
|---|---|
| 0x0c 0x12 0x13 0x29 0x43 | Tie |
| 0x0d 0x1e 0x28 0x41 0x42 | Turret |
| 0x0e | ProbeDroid |
| 0x0f | Atat |
| 0x10 | SoundBox |
| 0x14 | Destroyable |
| 0x19 | ObjGen (spawner; outcome blocks at +0x48) |
| 0x1f | Atst |
| 0x21 | Yacht |
| 0x24 0x2c 0x48 0x4d | Shuttle |
| 0x25 | TankDroid |
| 0x27 | Wingman |
| 0x2a | RadarDish |
| 0x2b 0x2d 0x2e | Convoy |
| 0x2f 0x30 0x31 0x34 0x35 | Train |
| 0x32 | Shield |
| 0x33 0x36 0x44 0x4b 0x4f | NonDestructible |
| 0x37 | Devastator |
| 0x3b 0x3c 0x3d 0x50 | Trooper |
| 0x3e 0x40 | AttackCraft |
| 0x46 | Vehicle |
| 0x47 | Atpt |
| 0x4a | PowerGen |
| 0x4c | TechItem |
| others | WorldActor_Handler |

Spawn gate (`Actor_CheckSpawnCondition`): most actors carry a flag at +0x60, counter at +0x64, minimum at +0x68
(ObjGen: +0x34/+0x38/+0x3c). `Actor_ApplyEventResult` applies the outcome block (`{counter, delta, flag, flagValue}`) on success
(block 0) or failure (block 1). `Actor_ApplyFlags(flag, state, counter, delta, counter2, delta2)` is the shared helper.
`Actor_GetStageCount` returns 1 or 2 depending on whether the second block (+0x88 for most types) is used.

## Misfiled functions in the range

0x004DE6DE is force-feedback code (named `FF_ApplyStickRumble`, low confidence); 0x004E5E00 and 0x004E5FFD are Insane video
sprite functions of the INSANE runtime (`Sprite_Create`, `Sprite_Destroy`). They are not mission code.
