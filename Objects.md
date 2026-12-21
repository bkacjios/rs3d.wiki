Each actor type has a handler `s32 Handler(GameObj *obj, s16 msg, void *data)` (see docs/missions.md for the type table).
Message ids come from the object system: 1/8 create, 2 destroy, 3 update (data = f32 dt), 4 draw, 5 hit, 9 mode set.

Per-object variables live in `GameObj.mem` and start with `ObjVarsHeader` (types/41_objects.h): frame at +0, ModelInst*
at +0x30, level actor record at +0x34, AiSys* at +0x38 (created with `AiSys_Create(&vars+0x38, 0, obj, callback, ...)`).

Naming pattern per type (prefix = Tie, Turret, Atat, Atst, Atpt, ...): `_Handler`, `_OnAiReset` (AiSys callback),
`_PlaySfx_<fxId>` / `_StartLoopSfx_<fxId>` / `_StopLoopSfx` (3D sound wrappers), `_SelectTarget`, `_UpdateMove`,
`_UpdateFollowLeader`, `_AimGun*`, `_SwitchAnim`, `_AdvanceAnim`, `_SwapModel`, `_SpawnEffects`, `_SignedAngleXZ`,
`_SignedAnglePitch`. All handlers are decompiled (src/Objects/*.c, spawn code in WorldObjects.c). The differential tests are in
tests/missions.

Notes on single types:
* Walkers: the turn toward the leader or formation is a quaternion step with yaw/pitch limits Atst +-360/+-20, Atpt +-25/+-25,
  Atat +-22/+-30 (rates at vars +0x60 / +0x58 / +0xf8). Atst_SwapModel loads the wreck model "atstdest". Atat StompNearby sends
  message 9 to list 0x11 within the foot radius.
* Atat_SpawnEffects_A: kind 0 explosion, kind 1 head; _B: dust along the object face.

Shared building blocks in src/Objects/objects.h (each documents its original):
`Obj_StepFlashTimer` (hit flash: t 0..1, ramp up 0.2 then down), `Obj_TiltFrameForFollow` (follow-leader prologue),
`Obj_UpdateHoverSpin`, `Obj_AdvanceAnim` (walker clip clock with footstep events), `Obj_StartLoopSfx[At]`, `VarAt<T>(vars, ofs)`
for vars blocks whose struct is not mapped yet. Vehicle types keep the AiSys at vars+0x38; Train and Convoy keep per-car state in
the block pointed to by AiSys+0x1a8.

Facts learned (the Ghidra output was wrong about all of them): `Ai_SelectTarget(ai, mode1, mode2, dt)` takes four arguments
(the actor's sight modes, 6 = keep); AI gun callbacks are `s32 (GameObj *obj, s32 which)` returning 0 and fire through
`AiMove_GunAimSpeed` + `Ai_FireWeapon` (the shell then gets message 10 with a small init block); `Trooper_UpdateFollowLeader`
has a dead branch (constant condition) calling Trooper_UpdateFollowGun, which is therefore unreachable.
