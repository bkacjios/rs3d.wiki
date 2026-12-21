Covers src/main/{message,object,camera,rsmath,radar,score,GameEvents}, src/craft, src/ai,
src/world and src/weapons. Types: [`types/30_object.h`](https://github.com/bkacjios/rs3d/blob/main/types/30_object.h), [`types/31_craft.h`](https://github.com/bkacjios/rs3d/blob/main/types/31_craft.h)
(C mirrors in the headers next to the sources). Names: [`annotations/functions.tsv`](https://github.com/bkacjios/rs3d/blob/main/annotations/functions.tsv).
`[I]` means inferred and not yet checked against the code in detail.

## Object system (message.c)

- `GameObj` is 0x3c bytes. The pool holds 192 objects (`g_objPool` 0x64b238), with a free stack at
  `g_objFreeStack` / `g_objFreeTop`.
- Object memory comes from pages (`ObjMemPage`, 0x204c bytes). Flag 1 means a small 0x80-byte block.
  Flag 4 means no memory. Flag 8 means delete pending.
- List nodes are 8 bytes `{obj, next, prev}`. The pool holds 2048 nodes (`g_nodesPool`).
  Node 0 is the head of the all-objects list and node 1 is its tail sentinel. The free list starts at 2.
  `g_ObjLists` (0x7071a0) holds the list ids for each object class.
- Handler signature: `s32 handler(GameObj *obj, s16 msg, void *data)`.

| msg | meaning | data |
|----|----|----|
| 1 | CREATE | creation params |
| 2 | DESTROY | - |
| 3 | UPDATE | `f32 *dt` |
| 4 | DRAW | `DrawMsgArgs*` |
| 5 | HIT | `ObjHitMsg {s16 src, u16, u16 type, u16 damage, f32 *pos}`; type 7 = scripted damage |
| 8 | CREATE_ALT | |
| 9 | set mode | `s32 mode` 0..2 |
| 0xb | query health | `{u16, s16 found, s32 value}` |
| 0xc | RESET / respawn | |
| 0xe | DRAW_CHILD | |

- Attached objects (`Attach_*`) are created with `OBJF_SMALL_MEM` and priority parent+1.
  They get one update with dt = 1/30 when created.
- `GameObj.unk_10` points to the `AiRec` of AI-driven objects. `GameObj.flags` bits 6-7 hold `3 - mode`.

## Frames and math (object.c, rsmath.c)

- `ObjFrame {pos, fwd, up}`. A matrix built from a frame has the columns (up x fwd, up, fwd):
  `Frame_ToMatrix`. `ObjBody` is a frame followed by a velocity.
- Euler angles are degrees in the order pitch, yaw, roll. `Mtx_SetEulerRot` uses `Math_SinCosDeg`.
  `Mtx_ToEuler` uses the asin at 0x568020. `Frame_GetEuler` uses the atan2 at 0x568130 (__stdcall, y, x).
- The constant at 0x5c03a0 (and at 0x5bf48c in craft code) is 57.29578 (radians to degrees).

## Models (object.c)

- opkg packages (.HMT/.HOB). `ModelDef` is 0x74 bytes: name, root node, skeleton, 4 LODs,
  node names, locators, radius, flags and reference count. The directory hash has 25 buckets.
- `ModelInst {def, lodDist, flags, lod, sphereSlot, drawNext, drawPrev}`.
- Locators are named points such as `player_StartPosition` and `trail_tn`.
  `Model_GetLocator*` returns their world matrix.

## Player craft (src/craft)

The player record `g_Players` is at 0x704d40, stride 0x2a0. `CraftVars` is at
`PlayerState+4`; see [`types/31_craft.h`](https://github.com/bkacjios/rs3d/blob/main/types/31_craft.h). Each craft file has the same structure:

| craft | Init | Control | Update | FireLasers | Handler |
|----|----|----|----|----|----|
| A-wing | 0040bbc0 | 0040bfd1 | 0040caf1 | 0040c924 | 0040d1a7 |
| Falcon | 00416690 | 0041692f | 004176c6 | 00416d5e | 0041787f |
| Interceptor | 00417d30 | 00417fc2 | 0041853c | 00418361 | 0041884f |
| Naboo | 00418d00 | 00419012 | 00419755 | 0041957f | 00419a46 |
| Speeder | 0041a4b0 | 0041a9c4 | 0041ba07 | 0041b6cf | 0041c0b8 |
| T-16 | 0041c780 | 0041ca09 | 0041cf00 | 0041ce38 | 0041d0a8 |
| V-wing | 0041f990 | 0041fcae | 0042085b | 004205d3 | 00420d83 |
| X-wing | 0042445a | 004247e1 | 00425170 | 00424f84 | 004255c7 |
| Y-wing | 00425a80 | 00425d50 | 0042650d | 00426055 | 0042685f |

Init, Control, FireLasers and Handler are decompiled for all 9 craft, and Update for all of them except the
speeder. The animation helpers still run in the original.

- **Handler** ([`src/craft/craft_obj.h`](https://github.com/bkacjios/rs3d/blob/main/src/craft/craft_obj.h), `Craft_HandleMsg`): the 9 copies differ only in vars
  size, model name, shadow size/type, trail table and the order of the frees. Messages: 1 create
  (params[0] = player as float; < 0 = not a player craft), 2 destroy, 3 update (Control then
  Update), 4 draw (model not in cockpit view 3, shadow, HUD), 5 hit (Craft_OnHit, then delete the
  projectile), 0xc reset (respawn, INVULN for 2 s). Paused (`g_LoopFlags & 4`): only destroy.
  Extras: Y-wing gets the ion cannon (`Secondary_Setup(1, 1, 255, 0)`); V-wing with
  `g_GameInfoFlags3 & 2` is drawn 1.4x with a bigger shadow; the speeder owns the tow cable
  and, while `g_CameraTracking` (0x64aea8) is set, only runs the cable.
- **Init**: `Craft_InitBegin` (status, craft type, `Craft_Reset`, shields), the tuning table
  (`Craft_ApplyTuning`, [`src/craft/craft_tuning.h`](https://github.com/bkacjios/rs3d/blob/main/src/craft/craft_tuning.h)), model nodes, then `Craft_InitSpeed`
  (stick throttle range). With `g_GameInfoFlags3 & 0x40` every craft has 40 shields.
- **Control**: throttle (action 9 brake, 0xc boost, 0x10 hard bank, 0x11 craft special), then
  `Craft_Fly` and `Camera_UpdateCraft`. Speed follows the target by accelStep/decelStep per frame.
- **Update**: lasers on action 0xd when refireTimer <= 0 (then += refireDelay, or unk_168 for
  multi-gun modes), secondary on 0xe (`Craft_UpdateEngine` then `Secondary_Fire`, FF effect 9),
  laser mode on 0xf (X-wing/Interceptor 3 modes; A/Y/Naboo/V toggle 2), auto-aim target, trails.
  X-wing cannot fire with S-foils closed. V-wing mode 1 is a gatling: heat +100/s, overheat at
  100 locks fire until heat < 30 and the trigger is released (cools 20/s).
- **FireLasers**: gun locator, cockpit gun offset (`Craft_LocalToWorld`) in view 3, auto-aim
  toward the vars' aim target (turn by 0.8 of the angle in the cockpit, 0.4 outside), then
  `Weapon_Fire(type 0 or 2, ..., speed 12.5 or 15)` and force feedback effect 8.

| craft | type | shields | min | cruise | max | brake/boost step | special |
|----|----|----|----|----|----|----|----|
| X-wing | 0 | 150 | 2.25 | 2.625 | 3.75 (x1.5 S-foils closed) | 0.1875 | S-foils (0x11), hard bank |
| Y-wing | 1 | 350 | 1.6875 | 2.25 | 3.375 | 0.1125 / 0.075 | ion cannon slot 1 |
| A-wing | 2 | 75 | 2.25 | 3.0 | 5.625 | 0.09375 | |
| V-wing | 3 | 150 | 2.25 | 3.0 | 4.5 (6.0 afterburner) | 1.0 / 0.45 | afterburner 12 s (0x11) |
| Speeder | 4 | | 1.875 | 2.625 | 3.5625 (halved in slow mode) | | air brakes (10/11), tow cable |
| Falcon | 5 | 400 | 2.25 | 3.0 | 5.625 | 0.09375 / 0.1875 | |
| Interceptor | 6 | 50 | 2.25 | 3.375 | 4.5 | 0.225 / 0.45 | |
| T-16 | 7 | 80 | 1.875 | 3.0 | 6.0 | 0.3 / 0.6 | |
| Naboo | 8 | 150 | 1.6875 | 3.0 | 6.0 | 0.3 | hard bank |

Flight tuning (CraftVars fields set by Init; X Y A V S F I T N = craft types 0..8):

| field | X | Y | A | V | S | F | I | T | N |
|----|----|----|----|----|----|----|----|----|----|
| speed | 2.625 | 2.25 | 3.0 | 3.0 | - | 3.0 | 3.375 | 3.0 | 3.0 |
| accelStep | 0.0625 | 0.025 | 0.046875 | 0.15 | - | 0.0625 | 0.15 | 0.2 | 0.1 |
| decelStep | 0.0625 | 0.1125 | 0.03125 | 0.33333334 | - | 0.03125 | 0.075 | 0.1 | 0.1 |
| turnScale | 1.6 | 1.3 | 1.6 | 1.6 | 1.4 | 1.3 | 1.6 | 1.8 | 1.6 |
| bankTurnGain | 1.75 | 2.0 | 1.8 | 1.5 | 1.8 | 2.0 | 2.0 | 2.0 | 3.0 |
| hoverHeight | 10.0 | 10.0 | 10.0 | 20.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 |
| rollGain | -30.0 | -40.0 | -40.0 | -40.0 | -40.0 | -30.0 | -35.0 | -30.0 | -40.0 |
| pitchGain | -30.0 | -35.0 | -38.23 | -45.0 | -40.0 | -45.0 | -45.0 | -35.0 | -45.0 |
| yawGain | 40.0 | 60.0 | 40.0 | 50.0 | 35.0 | 40.0 | 40.0 | 30.0 | 40.0 |
| bankLimit | 60.0 | 60.0 | 65.0 | 45.0 | 35.0 | 60.0 | 60.0 | 60.0 | 60.0 |
| pitchLimit | 180.0 | 180.0 | 180.0 | 75.0 | 35.0 | 180.0 | 180.0 | 180.0 | 180.0 |
| pitchRecoverRate | 0.75 | 0.75 | 0.75 | 0.75 | 0.75 | 0.75 | 0.75 | 0.75 | 0.75 |
| levelRate | 2.0 | 2.0 | 2.0 | 1.75 | 3.0 | 2.0 | 2.0 | 2.0 | 2.0 |
| rollImpulseDecay | 10.0 | 5.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 |
| pitchImpulseDecay | 5.0 | 5.0 | 5.0 | 5.0 | 5.0 | 5.0 | 5.0 | 5.0 | 5.0 |
| deadzoneX | 0.1 | 0.1 | 0.1 | 0.25 | 0.2 | 0.1 | 0.1 | 0.1 | 0.1 |
| deadzoneY | 0.1 | 0.15 | 0.1 | 0.25 | 0.15 | 0.1 | 0.1 | 0.1 | 0.1 |

Death path (decompiled, cockpit.c): `Craft_Die` (shields gone in the air: DYING, spin +-60
deg/s growing to 180, smoke, death camera, explodes after 6 s) -> `Craft_UpdateDying` (nose drops,
speed x1.01 per frame, any contact explodes) -> `Craft_Explode` (CRASHED|HIDDEN, explosion
camera, splash on water or fire + 2..4 explosions, 10..14 debris) -> `Craft_UpdateCrashed`
(slides 0.5 s) -> `Craft_SettleOnGround` (EXPLODED for 20 s, loop event 2 = life lost).
- **Update**: calls `Craft_UpdateEngine` (engine sound pitch, secondary targeting), `Secondary_Fire`
  and `Craft_UpdateTrails`.

### Flight model (src/craft/cockpit.c, decompiled)

Conventions: the world y axis points down (altitude = -pos.y). Angles are degrees in the order
(yaw, pitch, roll), the order of `Mtx_FromEuler` (its first angle is the heading). The player
matrix `g_Players[p].craft.orient` has the columns right (m0,m3,m6), up (m1,m4,m7), fwd (m2,m5,m8).
`CraftVars.body` is pos/fwd/up/vel at +4..+0x34; +0x34 is the trigger-zone id list
(`Player_GetZoneList`, `L3d_CheckZone`), not a velocity.

`Craft_Fly` (0040ecce), per frame:

1. Stick: `g_CtrlAxes[p][1]` (turn) minus dead zone `deadzoneX`, `[0]` (pitch) minus `deadzoneY`
   (quirk: its positive side subtracts `deadzoneX`). x0.85 in the cockpit views (camera mode 2/3).
   Squared response (`|x|*x`) unless ctrl flag 0x80, and not for craft types 3/4.
2. State: status 8 -> `Craft_UpdateDying`, 0x10 -> `Craft_UpdateCrashed`, 0x20 -> nothing,
   0x40 -> `Craft_UpdateInvulnerable` then fly. `Craft_RegenShields`: health += maxHealth/180 per s
   (types 0,1,5,8, not on difficulty 3).
3. Rates (deg/s): roll = turn*turnScale*rollGain*bankTurnGain; yaw = -turn*turnScale^2*yawGain;
   pitch = -pitch*turnScale^2*pitchGain (negated with ctrl flag 8). Turning toward the low wing
   halves yaw and multiplies roll by 1.5. In third-person views a "bank pull"
   |bank|/bankLimit * |turn|*2.5 * |yaw|*dt is taken off the pitch rate (scaled down above 45 deg).
   Impulses `rollImpulse`/`pitchImpulse` are added to the angles and decay linearly.
   Rates are then multiplied by dt. Out of bounds (status 2) keeps the rates set by
   `Craft_SteerInBounds`.
4. Assists: |pitch| >= 60 zeroes yaw. Auto pitch (ctrl flag 2): stick centred and |pitch| > 60
   (nose down, or level 10) -> pitchRate = pitchDeg*pitchRecoverRate*dt until |pitch| < 0.5.
   Auto level (ctrl flag 4, or always without flag 0x2000000, stick centred, |pitch| < 75):
   rollRate = -bank*levelRate*dt. Bank limit `bankLimit`, pitch limit `pitchLimit`. Rates below
   0.1 deg are zeroed. The angles are summed; fmod(angle, 180) is called and its result dropped.
5. `Craft_SteerInBounds` (level box g_LevelMin/MaxX/Z, steer toward g_LevelCentre),
   `Craft_LimitAltitude`, `Craft_ApplyKnockback` (pos += knockback*dt, rumble),
   `Craft_Collide` (below). A hit costs 20 shields unless `crashGrace` > 0 or ctrl flag 0x1000000;
   at 0 the craft explodes or dies.
6. Orientation: types 3/4 use `Mtx_FromEuler(yaw, pitch, 0)` then roll; other types in a
   cockpit view (or ctrl flag 1) multiply by the Euler rate matrix; otherwise roll about z,
   pitch about a horizontal axis (blending into the right axis when the nose is within ~23 deg
   of vertical), yaw about local y. Flying upside down starts CRAFTST_FLIPPING (0x200): pitch at
   +-6 deg/frame and roll upright at <= 180 deg/s until up.y > 0.
7. vel = speed * fwd; pos += vel*dt; `Craft_UpdateMatrix` (scale 0.0125, Falcon 0.021875).

`Craft_LimitAltitude` (004113b5): scrape sound/effect when ground clearance < 0.2..0.4 by type.
Flying craft: soft ceiling at -g_CraftMinY and floor at -g_CraftMaxY, each 2.5 deep: t = 0..1
scales fwd.y (re-normalised, up rotated with it) and the pitch; at t = 0 half the overshoot is
pushed back. Ground craft (types 3, 4): ceiling = hoverHeight above the ground one frame ahead;
within 0.5/0.25 (type 4) or 0.7/0.35 of the ground the smoothed normals (under the craft, 10
frames ahead, 60/40) set target pitch and roll, blended in at 1.25/s and 1/s unless the stick
is used.

`Craft_Collide` (00415750): probes = craft position + locators zt, zb, zl, zr, zf (table at
0x5e970c). Each is swept along vel*dt against object class 0xe and the ground; the nearest hit
wins, up to 5 rounds: zl/zr yaw away at 120 deg/s, zt/zb pitch away at 180 deg/s; centre/zf
head-on (|asin(up.n)| < 15 deg, fwd into the surface) on ground, or on an object with impact
>= 0.7, is fatal (returns 2, speed 0). Then a push out of the ground under the end point.
Hit objects get message 6 and, unless handled, MSG_HIT for clamp((5-impact)*8, 6, 40) damage
(500 when fatal). Returns 0/1/2.

Constant table at 0x5bf458 (f = float, d = double):

| addr | value | use |
|----|----|----|
| 5bf468 f | 180 | bank = -asin(...)*180/pi; flip roll speed |
| 5bf46c f | 1 | |
| 5bf470 f | 0.85 | cockpit stick scale |
| 5bf474 f | 1.2 | roll-button roll for types 0, 5 |
| 5bf47c f | 0.5 | |
| 5bf480 d | 2.5 | bank pull |
| 5bf488 f | 1.5 | roll toward the low wing |
| 5bf48c f | 57.29578 | rad to deg |
| 5bf490 f | 90 | |
| 5bf498 d | 60 | steep pitch: no yaw, auto pitch |
| 5bf4a0 d | 0.5 | auto pitch done |
| 5bf4a8 d | 75 | no auto level above |
| 5bf4b0 d | 45 | bank pull fade start |
| 5bf4c8 d | 0.1 | rate dead band |
| 5bf4d0 d | 0.4 / 5bf4e0 d 0.3 | |fwd.y| limits in roll-button mode |
| 5bf4e8 f | 0.25 / 5bf4ec 0.15 / 5bf4f0 0.1 | bank-axis blend near vertical |
| 5bf4f4 f | 57.295776 | rad to deg (second literal) |
| 5bf510 f | 2.5 | altitude limit depth |
| 5bf5c4 f | 120 | collide yaw speed |

### Secondary weapons (src/craft/xwing.c, decompiled)

There are 2 slots of 0x278 bytes at 0x707ae0 (`g_Secondary`, `SecondarySlot`), one per launcher
(slot 1 is the Y-wing's second launcher). The type and ammo come from `g_Lives[2]` / `g_Lives[3]`
(`Secondary_SetupFromProfile`); the type is also kept in `CraftVars.secondaryType` (+0x178).
Ammo 0xff is unlimited.

`Secondary_Update` (0x4218b4) runs every frame from `<craft>_Update` and returns 1 when a shot
goes off (the caller then calls `Secondary_Fire`, and one round is spent):

| type | behaviour | projectile (`Secondary_Fire`) |
|----|----|----|
| 1 | hold to charge (pitch-rising sound 0x3a, 3 s to full), release fires | 0xc, size 3/3/5 x max(charge, 0.25), damage scale 4 x (charge + 0.1) |
| 2, 5 | one shot per press | 0xa / 0xd, speed and damage from tables by `upgraded` |
| 3, 8 | homing: 0.5 s arming, then a target must stay in view 0.8 s to lock (sound 0x68/0x69); the next press fires at it. A tap within 0.42 s fires unguided (as type 5) | 0xa / 0xd at speed 4, message 10 (homing record) to the missile |
| 4 | bomb: only while upright (up.y > 0); 0.5 s arming; launch point tracked | 8 from locator "zb", velocity = craft vel + 4 fwd + 2 down |
| 7, 9 | one shot per press | 0xe (9 also gets message 10) |

- `SecondarySlot.fireOnRelease` (+6, from g_LoopFlags bit 0x400) makes the button release
  trigger instead of the press.
- The weapon is "offline" while player 0 flies the X-wing (cv+0x290 `craftSel` == 0, read by
  `Player_GetCraftType`) and is not boosting (`Craft_IsBoosting`); `power` (+0x24) then drains
  at 4/s. cv+0x290 is written by `GameLoop_CreatePlayerCraft` (0x46b8ee) from the per-player
  craft choice; the AT-ST walker set-up (0x462421) writes 0 and then puts the walker cockpit's
  object id over its high half (+0x292).
- In the cockpit view, rockets aim 0.02 x up lower (craft type 5: 0.01 x up and 0.05 x right).
- `Weapon_Fire` damage scale: the per-type tables give 1.0 (1.7 upgraded); homing type 8 1.5/2.2.

### Reset, start position and hits (src/craft/cockpit.c)

- `Craft_Reset` (0x413601): velocity 0, fire mode 0 and cameraMode 2 unless respawning
  (invulnerable: 2 s more), attached list renewed, `damageScale` 1 (2 with cheat bit 0x400),
  crashGrace 1 with saved cheat 0x20000, camera setup, controls latched, say-once pilot lines
  reset (`Craft_ResetGlobals`: ids differ on level 15), roll button off for ground craft (3, 4),
  force-feedback effect set by craft type.
- `Craft_PlaceAtStart` (0x40e765): nearest enabled checkpoint (actor type 2, game flag and
  counter conditions) to the respawn point, else actor `player_StartPosition` (its +0x84/+0x88
  altitude band and +0x8c box inset), else the level centre 10 above the ground with a 15 inset
  and the band -15..15.
- `Craft_OnHit` (0x413ad6): ignored while dying, after the mission (0x7064a0), with the no-crash
  cheat, or with status & 0x78. Impact effect by hit type (10/11/13 explosion, 12 fire, else
  smoke), damage, rumble 35 + 65 x min(damage/20, 1), pitch/roll kick (hitPitchKick +0x148,
  hitRollKick +0x138) away from the hit, cockpit shake, message 9 kind 0xb to list 15.

### Damage, pilot speech and rumble (src/craft/craft_fx.c)

- `CraftFx_ApplyDamage(cv, damage)` (0x413eb9) returns u8: shields minus damage (none during
  the crash grace); at 0 or below (NaN too) `Craft_Die`, the player's trails off, and 1.
  Otherwise speech by craft type: X-wing / Naboo say the low-shields pair once below 25 %
  while `g_RegenEnabled` (then cleared); Y-wing, A-wing and Falcon first try say-once lines
  (level 15 has its own ids); else `CraftFx_DamageSpeech`.
- `CraftFx_DamageSpeech` (0x41416d): every 5 s at most and on half the hits, a random hit line
  (not the last one); X-wing, Y-wing and Naboo may say 0x112, a warning pair or 0x102 instead.
- `CraftFx_Kill` (0x4143ff): shields -1, speech 0xf9, `Craft_Die`.
- `CraftFx_ExplosionRumble` (0x414437): with a craft it sets the rumble listener; without one
  it plays force effect 0x10 when the point lies within radius * 5 (* 7 with option bits 2/4).

### Turrets and animated nodes (src/craft/craft_anim.h)

- Every *_AnimFlap / AnimGun / AnimTurret rebuilds the node's local matrix: identity, pivot
  out, scale, then the rest rotation and the animated rotation (order differs per craft:
  Naboo and speeder rotate before the rest rotation), then back from the pivot plus offset.
- `Craft_FindAimTarget` (0x40c5d6, awing.c) is the auto-aim: lists 0x1f, 5, 6, 7, looking from
  maxDist/10 behind the craft, objects within maxDist*1.1, lead by distance / shotSpeed, inside
  the cone; the current target is kept, else the least distance * (1 + (1 - dot) * 180). Its
  `side` argument (1: not above the hull plane, 2: not below) serves the Falcon turrets.
- Falcon (falcon.c): two quad-laser turrets (range 18, cone cos 0.89), yaw and barrel pitch
  turn at 70 deg/s the short way round (`Falcon_TurretAngle`). Bug fixed in the decomp:
  `Falcon_Init` called `Falcon_FindNodes` with vars only; the original passes (cv, vars).
- Y-wing (ywing.c): the top ion turret yaws by asin of the target direction's x (15 deg/s)
  from the "scnd" locator and pitches at most 22.5 degrees, only toward targets below.

### Secondary-weapon HUD (src/craft/xwing.c)

- `Craft_DrawHud(player, args, frame)` (0x422ac6) fills SecondarySlot.hudSprites (10 HudSprite
  records, 0x30 bytes) and pushes them on the view's overlay list (HudView +0x08). Screen
  position = (screen size / 2) * projected point - anchor * (screen / 640x480); the projection
  is x * cot(fov/2) / z * 0.75, y * cot / z.
  - Slot byte +5 (`cheat100`, from cheat/option bit 0x100) turns on the two-ring reticle 2 and
    6 units ahead (raised 0.35 on the speeder, 0.7 on the T-16; from the cockpit camera in
    cockpit view). Its colour comes from `Hud_SetColor`: green, alpha 100 or fading with the
    arming gauge, times the slot's power.
  - Types 3 and 8 while armed: the yellow lock reticle; with a live lock the red lock marker
    (centre + 4 arrows) on the target, spread by 3 * cot / depth clamped to 1..5. A lock behind
    the camera (depth < 0.1) or off screen (|x| or |y| > 1.1) is dropped.
  - Type 4 while armed with a launch point: the yellow impact marker (alpha = gauge).
- `Secondary_Setup` loads the ten "ov/ov_*" textures and initialises the sprites;
  `Secondary_ResetSlot` sets power 0 while player 0's X-wing has its S-foils closed.

### Analog throttle (src/craft/naboo.c)

- `Craft_InitSpeed` stores the craft's min, cruise and max speed and steps. `Craft_ThrottleFromStick`
  (0x419fb3) maps the throttle axis to a target speed: cruise inside the dead zones (0.2), down
  to min at -0.95, up to max at 0.9. Speeding up goes by boostStep per call. Slowing down snaps to
  the target, except for 2 s after holdReset (X-wing foils opening, V-wing burner end). Then it
  goes by brakeStep / 2 and stops short of the target. The chase distance follows the stick by
  camStep (twice for craft type 4 while boosting).

### Engine force feedback (src/craft/naboo.c)

- `Craft_UpdateEngineEffects(target, speed, scale, kick, boosting)` (0x41a183): with option bit
  2 the engine rumble (effect 0) runs at level 1500 + boostUnits * (speed/scale - cruise), at
  least 500, 9500 while boosting. With bit 4 and `kick`, a change of throttle target gives a
  kick: effect 2 for a step up beyond 0.9 * accelStep, effect 1 for a step down beyond
  0.9 * decelStep (speeder: leaned 45 degrees by actions 10 / 11).

### Snowspeeder tow cable (src/craft/speeder.c)

`Speeder_Update` (0x41ba07): ACT_SECONDARY near a walker leg (within 2.5, height within 1.5)
hooks the cable (`cablesLeft`, unlimited by default) and halves the speeds. The walker gets
message 9 kind 0xc (hooked), 0xd (released: second press, or the cable slips: CheckWrap fails or
the height drifts > 2.6), 0xe (tripped: 0.5 s after the third lap; tow cutscene).

Cable state ([`src/craft/towcable.h`](https://github.com/bkacjios/rs3d/blob/main/src/craft/towcable.h), src/craft/towcable.c): one `TowCable` at 0x708100
(state 0 idle, 1 attach, 2 paying out, 3 wrapped, 4 released; `serial` counts attaches and is
passed to the walker, which hands it back to `TowCable_CheckTarget` to release a wrapped cable)
and a ring of 60 `TowSegment`s (0xe0 bytes, "cable" model instance each) at `*0x7080f8`.
`TowCable_SegmentMatrix` builds (side, up, dir) around world up, scaled (0.0004, 0.0004, length).
`TowCable_Draw` widens the strand with the camera distance ((d - 1.2) * 6.2, clamped 1..15).
`TowCable_Update`: attach places segment 0 (hook to attach point); while paying out the head
segment stretches to the hook and a new one starts at 0.33 units; with the walker's legs given,
segments 2.. are pulled towards the nearest leg at 0.42 units/s (not closer than 0.17) and all
are re-aimed at the next newer one; released segments fall (0.22 units/s^2) to the ground and the
cable goes idle once all have landed. `TowCable_CheckWrap` follows the speeder from leg to leg
(flags: direction, current leg); skipping a leg or turning back slips the cable, passing leg 0
(up) or 3 (down) counts a lap.

### Trails

Source: src/craft/trails.c (0x41e640..0x41f98b), types in [`src/craft/trails.h`](https://github.com/bkacjios/rs3d/blob/main/src/craft/trails.h).

- State: one `TrailSet` (0x18 bytes) per player at 0x7080e0. Only player 0 exists: the tow cable
  pointer follows at 0x7080f8. `Trails_Create(cv, player, params)` takes the craft's
  `CraftDesc.trailParams` (count + `TrailDef[]`, 16 bytes each: locator name and index, flags,
  width, life). It allocates two id lists, `loc[0]` (wing) and `loc[1]` (boost), with 0xffff for
  "none".
- Wing trails (`TRAILF_WING`) follow the S-foil state that the craft code requests with
  `Craft_SetSFoil(player, state, time)`. State 1 uses colour table 0x5e9f80 and life * 6. State 2
  uses 0x5e9f90 and life * 7. The width is width * 0.0035. A nonzero time drops the request back
  to 0 after that many seconds. A changed request deletes the trails, and the next frame makes
  them again (idle -> on).
- `Trails_KillAll` sets state 0 (idle), so trails come back. `Trails_KillPlayer` (craft dying)
  sets state 2: no wing trails until `Trails_Reset`.
- Boost trails (`TRAILF_BOOST`, width * 0.008, life * 3, colour 0x5e9f78) are shown by craft type:
  A-wing (0) while `Craft_IsBoosting(0)` is 0 (as written: inverted), 2 above speed 4.5,
  3 above 3.6, 7 above 3.9, 8 above 4.8, others never.
- Levels 5 and 0x11: no boost trails, and only wing trails with a colour index (flags high
  nibble) are made.
- Speed glow (`Trails_UpdateGlow`, was Craft_TrailWidth): the quads of the "glw_a" mesh
  (A-wing also "glw_b"; types 1, 2, 3, 7 glw_a only; max 4 quads) are scaled about their centres.
  The target scale is a linear map of speed (table 0x5e9fa0, `TrailGlowTuning` per craft type),
  plus a gain for acceleration or minus a gain for deceleration, clamped at maxAccel. The scale
  moves toward the target at growRate / shrinkRate per second and is capped at 2.2. Each quad
  is then turned about its normal by dot(world up, craft up) * 90 degrees. The vertices are
  written back into the mesh as s16. `Trails_SetupGlow` clears the mesh's cache flag for this.

### Engine sound and glow

Source: src/craft/craft_fx.c (0x414510..0x41574f), types in [`src/craft/glow.h`](https://github.com/bkacjios/rs3d/blob/main/src/craft/glow.h). The craft's
MSG_CREATE creates two helper objects.

- `EngineSound_Handler` (data: craft id, craft type) owns a 3D emitter at the craft's position and
  velocity. Its tuning comes from `EngineSoundDef` (0x5e9420, per craft type: fx, volumes, range,
  speed range, pitch). With progress bit 2 (the "rmobil" model of craft type 3), player 0's craft
  uses fx 0x78. Every frame the pitch bend is
  `8192 - fwd.y * climbPitch + pitchRange * (speed + 0.5 - minSpeed) / (maxSpeed - minSpeed)`,
  clamped to 0..0x3fff. Diving raises the pitch. A hidden player craft (`CRAFTST_HIDDEN`) is set
  to volume 0.
- `Glow_Handler` (data: craft id) keeps a `CraftGlow` in obj->mem and sets the model's LOD table
  to 0x5e95d0. `Glow_Setup` identifies the model by name (awing, vwing, xwing, ywing, snowspeeder,
  falcon, tie_inter, t16, koelsch). Other models get no effects. On MSG_DRAW (`Glow_Draw`):
  - "wnd_a" (canopy) gets material `g_GlowMaterial` (`Glow_LoadTexture`, U scale 0.2).
    `Glow_MapCanopy` sets its UVs from the eye-to-vertex direction: u = (1 - d.x) * 4,
    v = (1 - d.z) * 4.
  - "crm_a"/"crm_b" (chrome, koelsch only): `Glow_MapChrome` reflects the view direction about the
    vertex normal and uses r.x, r.z. Quirk: the normal is not rotated into world space. In the
    frontend the eye is moved 70 % of the way from the model to the camera.
  - "eng_a"/"eng_b" (engine flames, one per frame alternately): `Glow_Flicker` pushes the z of the
    vertices near vertex 0's z back by rand() % amount. The amount is
    1 + 1024 * (speed + 0.5 - min) / (max - min), with a speed range per model.
- `Glow_Create` / `Glow_Draw` / `Glow_LoadTexture` are also used by the frontend craft screens.

### Cockpit view

Source: src/craft/cockpit.c (0x40d660..0x40e38b), types in [`src/craft/cockpit_view.h`](https://github.com/bkacjios/rs3d/blob/main/src/craft/cockpit_view.h).

- `Cockpit_Handler` (created by GameLoop_CreatePlayerCraft, data f32 player) allocates
  `CockpitVars` (0x1e8 bytes, pointer in `g_Cockpit` 0x645a3c). It loads the model `c_xwg`,
  `c_ywg`, `c_awg`, `c_vwg`, `c_spdr`, `c_fal`, `c_tie`, `c_t16` or `c_kolsch` by craft type.
  Quirk: MSG_DESTROY frees the model but not the 0x1e8-byte block.
- MSG_UPDATE: the model is placed at the craft's matrix, scaled per craft type (0x5e8d70), and
  offset by `sway`. The cockpit camera's offset is set from the scaled eye offset (0x5e8cd8). The
  Falcon moves the matrix by the eye's x first. The sway follows the sticks:
  - x += turn * -0.005 (* 1.3 while ACT_VIEW in normal steering), up to +-0.025;
  - y += pitch * 0.005, up to +-0.015;
  - z = pitch * 0.005.
  It is skipped with ACT_LOOK, in a dead zone of 0.1 on the turn axis, or with ACT_VIEW in the
  alternative steering. x and y spring back by 0.00125 per frame. `Cockpit_HitShake` kicks x and
  y by 0.005 on a hit.
- `hideTimer` counts down (Ywing_Update sets it to 2 s on a cockpit secondary shot). It is copied
  to `g_CockpitHideTimer`, which the camera and radar read with `Cockpit_GetHideTimer` (was
  Craft_GetHeightLimit).
- MSG_DRAW links the model into the draw list in the cockpit view (camera mode 3) when all of
  these hold: option bit 0x20 is set, the craft is not `CRAFTST_HIDDEN`, `hideTimer` is 0, and no
  type-4 secondary with ammo is armed. It also sets the cockpit pass's near/far planes per craft
  type (`Cockpit_GetClipRange`; default 0.117 / 93.75).
- Warning lights: meshes named in a list per craft type (0x5e9080, "ckpg1r" ...). They blink
  through off, fade in, on and fade out, with phase lengths from `g_CockpitBlink[row]`. The alpha
  goes into byte 3 of a shared red, green or white colour. Quirk: a missing mesh shifts the blink
  rows of the later lights.

## Camera (src/main/camera.c)

Both fixes are `RE_FIXES` only; without it the camera code is the original.

The rest of the camera code (look-at, ground clearance, target ref, set-up, hand-off, mode
switch, look input, view keys, orbit, free look, clip to world, tracking, death/explode views,
tow view, level cutscenes, respawn, init) is in src/main/camera_util.c. They are kept
apart from camera.c because rogue_camfix.dll links camera.c alone. In that DLL,
tools/camfix/orig_math.c forwards the helpers camera.c calls to the EXE.
`Camera_Setup(vp, type, body)` calls `Camera_SetupForCraft(table, vp, body, 3/64,
CraftVars.cameraMode)` (5 arguments; the Ghidra decompile shows 3).

- Records: `g_Cameras[player][16]` at 0x705520 (stride 0xf8, 0xf80 per player), struct `Camera` in
  [`src/main/camera.h`](https://github.com/bkacjios/rs3d/blob/main/src/main/camera.h). The viewport's active camera is `Viewport.camera` (0x705004 + vp * 0x12c).
  `Camera_SetupForCraft` (0x46296c) fills the 16 slots from a per-craft table
  (`0x5f7810[craftType]`, 0x3c bytes per entry: mode, type, flags, speed, offsets scaled by 3/64).
  Entry 0 is the cockpit (type 1 attach), entries 1-3 are chase views (type 3) with
  speed 8.0 / 4-8.5 / 3.5-8.0.
- Frame order: `GameLoop_Run` dt = real frame time (1/30 if the timer gives <= 0, clamped to 0.1)
  -> craft Control -> `Camera_UpdateCraft` (0x46127b: sets restDist from the craft's camDist,
  maxSpeed = baseSpeed * zoom in mode 1, the look-back blend of `offset`) -> `Camera_Frame` ->
  `Camera_UpdateAll` -> `Camera_UpdateChase` (0x45e03b, decompiled in src/main/camera.c) per camera.
- Types (`Camera.type`): 0 position + Euler, 1 attach to the follow matrix, 2 Euler + offset,
  3 chase, 4 blend between two cameras. After the type: mode 4 shakes; flag 8 keeps the camera
  within 2.5 of the pivot point (and undoes the frame's move when the view faces against the
  pivot); mode 0 snaps to the pivot at 8.75; then `Camera_ClipToWorld`.
- Chase (type 3): target = follow matrix (player orient) * offset. The camera moves along
  (target - pos) at `speed`; it snaps when within 0.01. The speed controller:
  `desired = min(|dist - restDist|, 1) * maxSpeed`; `step = min(|desired - speed|, maxSpeed) * dt`;
  a step below 0.01 is dropped; `speed` moves by `step` towards `desired` and is clamped to
  `<= desired` (drops are immediate).

- Orientation (`Camera_Update` 0x45f109, `(viewport, cam, dt)`, decompiled in src/main/camera.c),
  after `Camera_UpdateChase`. `Camera.target` (+0x74, "target_matrix") and `targetOffset` give
  the look-at point. Type 1: look at it with the target's roll, or (flag 0x800, cockpit look)
  target rotation * rot(lookYaw +0xd0, lookPitch +0xe0). Types 2/3, mode != 1: `Camera_LookAt`
  with roll 0 (immediate). Types 2/3, mode 1:
  1. turn the view straight at the target point (immediate, skipped below 0.01 deg);
  2. roll error = angle between the view's up (swung so the view faces along the target's
     forward) and the target's up, signed by the target's forward;
  3. roll the view about its forward axis by `error * k` per frame, k = `rollRate` (+0xac:
     0.05 / 0.065 / 0.075 by craft type). With the roll button (option 0x2000000, action 0x10)
     held in alt steering or while dying: no damping (full error), or k = the look-back blend
     timer (+0xa8, 0..1) while it is non-zero and the craft is inside the level box.
  Type 4 blends Euler angles (or looks at the shared target); when done the viewport switches to
  `blendB`. Afterwards flag 2, or player option 0x40 outside the cockpit, forces roll 0. Flag 0x20
  counts `respawnTimer` (+0xec) down and calls `Camera_Respawn` (then 1000 s).
- Viewport record (0x705000 + vp * 0x12c): +0 active, +4 camera, +8 view block passed to
  `Camera_ApplyView`: +0x18.. size and centre, +0x28 fov 65, +0x2c near 0.1171875, +0x30 far 93.75,
  +0x34 view matrix (`Camera_Init` 0x461711). `Camera_ClipToWorld` backs the camera off a hit by
  twice the near distance.
- Tracking cameras `g_TrackCameras[vp][4]` (0x7064c0): 0 hand-off blend, 1 death/explode view,
  2 level cutscene (`Camera_StartCutscene`, actor name kept in respawnRef), 3 tow cable view
  (`Camera_TrackObject` + `Camera_UpdateTowView`).
- Per-frame constants without dt in the camera path: only the mode-1 roll fraction (step 3,
  both `rollRate` and the blend-timer fraction). Everything else is time-based: the chase speed
  controller (but see minDt below), `Camera_UpdateCraft` (look-back timer +-dt, offsets lerped by
  the timer), `Camera_UpdateOrbit`, `Camera_UpdateLook`, `Camera_UpdateFreeLook`,
  `Camera_UpdateTracking`, the blend camera (`blendTime += dt`).
  Fix (src/main/camera.c, `Camera_PerFrameFraction`, marked `FIX (not original)`): the fraction
  is applied as `1 - (1 - k)^(dt * 30)`, so the roll converges at the same rate in seconds at any
  frame rate; returns k unchanged when dt * 30 rounds to 1 (steady 30 Hz, and `Camera_SetMode`'s
  dt = 1/30). The original rolls in faster above 30 Hz (it does not lag).

### Why the chase camera falls behind the ship (original bug)

`Camera.minDt` (+0xa4) is set to 1/30 by `Camera_ResetState` (0x46280f) and afterwards only goes
down: every frame `Camera_UpdateChase` does

    if (dt > minDt && minDt != 0) { pos += (dt - minDt) * speed * dir; dt = minDt; }
    minDt = dt;

so `minDt` becomes the shortest frame time seen since the last reset (mission start / respawn),
and the speed controller and its 0.01 dead band run with `minDt` instead of the real dt. At the
30 Hz the code was tuned for, `minDt == dt` and the controller is a 1 s first-order lag with a
0.3 unit/s dead band. On a PC that runs faster than 30 Hz (any modern machine, Wine), one short
frame (timer jitter, a frame right after a stall) lowers `minDt` for the rest of the mission:

- the speed can only rise by `|desired - speed| * minDt` per frame, i.e. (dt / minDt) times slower;
- the dead band grows to `0.01 / minDt` units/s (2 ms frame: 5 units/s, 1 ms: 10 units/s);
- once `maxSpeed * minDt < 0.01` (maxSpeed 8: minDt < 1.25 ms) the speed cannot rise at all.

Speed drops are immediate (`speed = desired` when the camera gets close), but the speed then
cannot climb back to the craft speed (2-3.5 units/s cruise, more with boost; maxSpeed is 8 in the
default mode 2). The gap to the target grows every second the craft flies faster than the frozen
camera speed: the camera "gradually falls behind the ship", and gets worse as the mission goes on
(each shorter frame lowers `minDt` further). No integer truncation or float precision issue is
involved; it is pure frame-time dependence.

Fix (src/main/camera.c, `Camera_ChaseStep`, marked `FIX (not original)`): `minDt = dt` every
frame (no ratchet, no sub-step) and the dead band is a rate (`0.3 * dt`, = 0.01 at 30 Hz). At a
steady 30 Hz the result is identical to the original. `RE_FIXES` only; without it, the
original code; `RE_DISABLE=Camera_UpdateChase` runs the EXE's own function.

## AI (src/ai)

- Target selection (`Ai_SelectTarget` 0x401a6a, src/ai/ai.c; `AiTarget` at AiRec+0x114):
  runs once a second while `target.enabled`. A named actor (`actorName`) wins. Else the nearest
  object (Ai_InRangeXZEx distance, inside `cosLimit`/`range`) of class `mode1`, then `mode2`
  (6 = clear the target). Classes: 0 player list (1); 1/2/3 one list per side (AI mode 1:
  9/0/8, else 7/5/6); 4 all four plus 0xc/0xd; 5 list 0xc/0xd; 7-10 like 0-3 but only targets
  with AI mode 0. AIs with mode 1 (except classes 0, 7-10) then roll for the player: always when
  nothing was found, else 20/40/60/80 % by difficulty; a second roll (0/20/40/60 %) uses
  `playerCosLimit`/`playerRange` and prefers the player over the target found. Picking the
  player toggles `playerLock` and delays the next selection by 5 s.

- `AiRec` ([`types/31_craft.h`](https://github.com/bkacjios/rs3d/blob/main/types/31_craft.h)):
  - health at +0x190: either a per-difficulty table indexed by `g_Unk705508`, or a plain value when +0x1a7 is set
  - object id at +0x198
  - mode at +0x19a (0..3)
  - target link at +0x114
  - guns at +0x138 and +0x164
  - +0x00 allocator header, +0x1a8 `vars`: the object's own variables, which follow the
    0x1ac-byte record. `AiSys_Create` (src/ai/ai_sys.c) takes one block from `AiSys_AllocVars`:
    pages of four 0x1ac-byte slots, with a free-page list and a full-page list. A block takes
    ceil(size / 0x1ac) adjacent slots. The first-fit search stops one slot short, so a new page
    is opened more often than needed.
- Movement mode (+0x112), state in `AiRec.move` (`AiPath` / `AiRoam` / `AiChase`, src/ai/ai_movement.c):

  | mode | behaviour | update function |
  |----|----|----|
  | 0 | none | - |
  | 1 | spline path with branch choices (`choice->opt1/opt2`) and game-flag tests | `AiMove_UpdatePath` |
  | 2 | roam inside a sphere around an area actor | `AiMove_UpdateRoam` |
  | 3 | roam inside an x/z box from an area actor | `AiMove_UpdateRoamBox` |
  | 4 | chase the player round obstacles | `AiMove_UpdateFollow` |

  Roaming (modes 2 and 3): the object flies along its forward vector at `roam.speed` and turns
  towards `roam.goal` by at most `curTurnRate` degrees per 1/30 s (snapping once within 0.01
  degrees). The area test uses the position one second ahead. On leaving, the first turn is a
  half turn back (sphere: about the outward direction; box: about the side's inward normal);
  later ones aim back in, but only after the object has lined up with the last goal and when the
  turn needed is under 112.5 degrees. Inside, every `wanderPeriod` (+ random variance) seconds
  it turns by `wanderAngle` (+ variance) left or right about its up vector. With moveFlags 4
  (ground units) only the heading counts and the height follows the terrain.
  `AiMove_Update` dispatches on the mode.

  Path (mode 1): the spline parameter advances at speed / length. The speed blends towards a new
  target speed on a sine curve. Path events (`AiMove_PathEvents`) run at the spline nodes. At the
  end of a path, `AiMove_PickBranch` picks the next one: a random choice, or a choice by game
  flag or counter. It can also wait for a flag or counter. Without a next path the AI gets
  `ownsObject`. `AiMove_PathSpline` adds a random lateral variance, bob and roll, the offset
  angle/length and, for ground units, terrain following.

  Chase (mode 4, `AiChase`): the AI flies at the player (or at its idle target while the player
  object has flag 0x10), at `speed`, turning at most `turnRate` degrees per second. When the
  target is behind, the rate is multiplied by `behindTurn`. Each frame `AiMove_Sense` fills the
  `AiSense` grid: 7 yaw rows x 3 pitch columns of free distances, stored as bytes scaled to
  `range` (skill * 5).
  - Terrain probes go ahead and at +-2/3 of the yaw spread. A probe that hits fills the cells
    round it from the hit normal (`AiMove_SenseHit`). A clear one is repeated pitched down
    (`AiMove_SenseHitLow`).
  - Object probes go ahead, up, down and at +-1/3 of the spread. They shorten their cells. The
    object straight ahead becomes `blockerId`.
  - `AiMove_PickDirection` acts when the cell ahead is closer than `minClear`. It picks the first
    clear row (or the freest), level before up before down, and breaks ties with rand() & 1.
    It returns a code 0..7, or 8 for none.
  - A dodge steers at a point ahead in that direction. It is re-checked every 0.2 s, and the AI
    then holds course for range / speed seconds.
  - Within 0.5 of the ground the goal becomes 10 units above it (y grows downwards). With an
    area actor (box type 6, sphere type 7) the AI flies back to its centre once it leaves.
  - Near the player it matches the player's speed. Flying straight while the goal gets farther,
    it wobbles randomly.
  - Under the ground, or at grid distance 0 to `blockerId`, it sends itself MSG 9 kind 6. The
    blocker first gets a MSG_HIT of 66.67 * (3 - its model's +0x48 value).
- Target queries (src/ai/ai.c): `Ai_CollectTargets` casts a ray (cut short by the terrain)
  through one object list and returns up to 8 model hits, nearest first (`AiRayQuery`).
  `Ai_FindBestTarget` scans several lists for objects inside a cone and a distance band and sorts
  up to 32 by distance + (1 - cos) * 100 (`AiConeQuery`). Both sort with a recursive quicksort.
- Guns may fire (`AiMove_GunAimSpeed`) when the gun's ray hits nothing, or when the first object
  hit other than the AI itself is fair game: for an AI in mode 1 one not in mode 1 (or, with
  `target.idleOnly`, one in mode 0), for the others one in mode 1.
- Level records: `Ai_InitHealth` keeps the health in the actor record (+0x54) so a respawned
  object keeps its damage; `Ai_OnDestroyed` puts a record that only left (not destroyed) back on
  the map, counts kills (`groupCount2`) and applies the record's game flags; `Ai_SaveState`
  stores position and Euler angles back.
- The script API (0040b280..0040bbaa) is used by per-level scripts. The function tables are at
  0x5e8738, 16 bytes per level (init, start, end, update). Game flags are at 0x70547f[n],
  counters at 0x70525c[n], and timers are in `g_LevelTimers`.

## World (src/world)

- `World_GetHeight(x, z, cache, out)` (0x4c8ba0, decompiled in src/world/world.c; `cache` is
  unused) returns the ground height. The map (`g_TileMap` 0x703fa0, `g_MapWidth` x `g_MapHeight`
  at 0x703fd8/da) holds a tile index (& 0x1fff) per cell into 0x1e-byte tile records
  (0x703fa4). A cell is 2 units: 4x4 quads of 0.5, with 5x5 signed height samples at record +5.
  Each quad is two triangles split on fx == fz; height = sample * (0x703fb0 / 256) + 0x703fb8.
  Outside the map the height is 0 with normal (0, 1, 0). Coordinates outside the level box are
  wrapped by 2 units first (quirk: the upper test compares x - minX with the absolute maxX).
  Tile flag 8 or 0x10 marks water (`World_GetSurfaceType`).
- `World_GetHeightEx` (0x4c8fb1, decompiled) has the same height but a smooth normal: the three
  vertex normals of the triangle, each from the samples on both sides of the vertex (from the
  neighbour tiles at tile edges; quirk: on the low x / z side column / row 2 of the neighbour is
  read instead of 3), interpolated and normalised.
- `World_LineOfSight(from, delta, cache, out)` (0x4c9973, decompiled) walks the map cells along
  the segment in cell units (x, z / 2) and sample units (y). A cell whose maximum height (tile
  record +3) is above the segment's lower end gets the exact test `World_LosStep` (7 args: start
  in quad units, heights, step, tile record), which intersects the ray with the 32 triangles of
  the tile. Returns 1 on a hit; `out` then gets World_GetHeight at the hit point,
  `dist = |delta| * t` and `unk_18 = t`.
- `World_GetSurfaceType(x, z, cache)` (0x4ca7e6, decompiled): 1 (water) when the tile has flag 8,
  or flag 0x10 and the quad's corner sample >= `g_WaterSampleLevel` (0x703dc0). No bounds check.
- `Actor_Find(name)` finds a level actor. The hash is `h = h*33 + c`, starting at 0xffff,
  with 256 buckets.
- Round 10 re-checked the four World functions against the disassembly (every branch, NaN
  case and argument order): no differences. The call-count gaps are inlined ftol.

## Weapons (src/weapons)

- `Weapon_Fire(type, owner, frame, params, flags, speed, damageScale)` (7 args) creates a
  projectile and returns its id. Base damage comes from a table indexed by difficulty (+0x38
  for the player's shots), times damageScale (ftol). Player lasers pass `CraftVars.damageScale`.
  A bomb reads a velocity right after the frame (an `ObjBody`).
- Projectile handlers (decompiled, layouts in [`src/weapons/weapons.h`](https://github.com/bkacjios/rs3d/blob/main/src/weapons/weapons.h)):
  - `Laser_Handler` (weapons.c): `LaserVars`. Homing types 1, 4, 5 get a 0x108-byte gsys_malloc
    block (never freed). A bolt starts 1/30 s ahead plus the model length. It lives 1.5 s
    (player 1.875 s); after that it shrinks (size.z -= 0.2, damage -1 per frame) until gone, or
    explodes when MSG 10 kind 2 mode 1 set the 0x40 bit. Object hits use
    `Weapon_FindTargetAhead` over 3.5 frames of travel, spread over 3 frames: obj->flags & 0x600
    is the frame phase (g_RenderFrameCount % 3) in which the bolt tests, and a hit beyond 34 % /
    67 % of the sweep moves the bolt to a later phase. The owner is immune for the first second.
    A hit sends MSG_HIT {self, owner, type, damage, pos}; the receiver clears sourceId when it
    takes the hit (then a small explosion). Ground: hit when `height <= y` (y points down), then
    `Sfx_SpawnGroundImpact` and an impact sound. A dynamic light (`DLight_Handler`, which is
    the world DLIGHT object) follows the player's bolts and AI bolts not aimed > 10 deg down.
    4 shared fly-by emitters within 1.5 units of the listener. Class query (MSG 0xb): 0x1000,
    0x1001 for type 12.
  - `Bomb_Handler`: `BombVars` (0xdc, malloc'd): three camera-facing sprites (bomb + 2 trail
    sprites that follow at 10 % per frame), gravity 12/s^2 on vel.y. On an object hit or the
    ground: `Bomb_DamageArea` (radius 2.5, damage * sqrt((r - d) / r), type 9, to class 0xe
    except the object hit directly), water splash on surface type 1; MSG_DESTROY plays the big
    explosion. age is never advanced, so the owner can never be hit. Class 0x1005.
  - `Missile_Handler` (wpn_missile.c): `MissileVars` (0xc4). Motor burns 3 s (cluster 0.2 s,
    12 s or the given time once a target is set); then `Missile_Turn` only. With a target
    (MSG 10 kind 0) homing starts after homeDelay (0.2 s) through `Missile_Steer`. Hits use
    `Weapon_FindTargetNear`; missiles are themselves in class 0xe (can be shot: type 11 only).
    Smoke trail via `Sfx_CreateTrail`; cluster missiles call `Missile_Split` at burn-out.
    Classes 0x1002 (10, 11), 0x1003 (13), 0x1004 (14).
  - MSG 10 (modifier) kinds: 0 target (+2 id, cone/turn data), 1 scale damage (+0x18, clamped
    65535), lasers 2 range / end mode, bombs 6 radius, missiles 3 turn rate + damage, 4 delay.
- Effects: `Explosion_*`, `Fireball_*`, `Flash_*`, `Shockwave_*`.
- Missile helpers (wpn_missile.c, decompiled round 10). MissileVars fields: +0x53 avoidGround,
  +0x5c accel, +0x60 steerTimer / +0x64 steerInterval, +0x68 turnRate (degrees per 1/30 s),
  +0x6c maxSpeed, +0x74 soundTimer, +0xc3 passTarget.
  - `Missile_Steer` (0x4c767b): turns toward the target's position plus a look-ahead of
    4 / vel per axis times 30 * dt (quirk: divides by the velocity, so a fast missile leads
    less). With avoidGround it pitches up by at most 15 degrees near the ground.
  - `Missile_Split` (0x4c7ec5): 7 `Weapon_Fire(10, ...)` with `g_SplitMissileSize`, tilted 6.25
    degrees at 60-degree roll steps; MSG 10 kinds 0 and 5 pass the target on.
  - `Missile_PickTarget` (0x4c80f7): AiConeQuery over lists 0x1f, 5, 6, 7, filled round robin.
  - `Missile_FindTarget` (0x4c64e4) has no callers.
- `Weapon_FindTargetAhead` (weapons.c): quirk: *out is the last object tested, not the nearest.
- Effects (src/weapons/explosions.c, decompiled): `Explosion_Spawn/SpawnSmall/Handler`,
  `Fireball_Spawn/SpawnEx/Handler`, `Flash_Spawn/Handler`, `Explosion_LoadTextures`. Each
  object holds one ViewSprite (EffectVars: pos +0x30, frame +0x3c, age +0x40, alpha +0x44,
  size +0x48, growth +0x4c, kind +0x50) in list `g_ObjListIds[10]`. `Shockwave_Spawn/SpawnType`
  (weapons.c) create the DLIGHT object (radius 6, pos.y - 1, flags 0x300, fade 20).
  `Weapons_Init/Shutdown` load and free the weapon models, sprites and textures.
