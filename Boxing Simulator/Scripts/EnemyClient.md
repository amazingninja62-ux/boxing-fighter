---
tags: [boxing-sim, script]
---
# EnemyClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]] |

## What it does
For every hitbox in `Workspace.Enemies` clones the Blender model from `ReplicatedStorage.Enemies` into `Workspace.ClientEnemies` and moves it smoothly onto the hitbox each frame (BulkMoveTo). Animations: walking bob + leg swing (`LL_`/`RL_` parts around HipL/R), guard bob, punch = wind-up (arm pulls back) → strike forward → recover, alternating arms (`L_`/`R_` parts around ShoulderL/R) when `AttackSeq` changes. Health bar billboard (name, bar, HP text; bosses gold 👑 + red bar), white Highlight flash + floating damage number on `HitSeq`, poof + hide on death, reappear on respawn. Only draws enemies within 220 studs.

## Settings you can change
- `DRAW_DISTANCE = 220`
- `WINDUP, STRIKE, RECOVER = 0.45, 0.12, 0.3`

## Talks to
Reads hitbox attributes from [[Boxing Simulator/Scripts/EnemyManager|EnemyManager]].

## Notes
- The full code lives in Roblox Studio (open the script there).
-
