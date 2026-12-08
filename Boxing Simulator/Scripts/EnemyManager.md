---
tags: [boxing-sim, script]
---
# EnemyManager
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]] |

## What it does
Spawns an invisible hitbox part per enemy (from `Workspace.EnemySpawns`) into `Workspace.Enemies` with attributes Enemy, Area, Boss, Health, MaxHealth, State, AttackSeq, HitSeq, LastHit. Runs the AI 20×/s: chase the nearest player inside the same area, wind up 0.45 s and punch (Humanoid:TakeDamage) if still in range, otherwise walk home; stays inside its area and on the ground (raycast). Handles player punches (`PlayerPunched`): hits the closest enemy in front within reach, damage from `AreaConfig.PlayerDamage`, small knockback. On death: gems to every contributor (last 30 s), first boss win raises `BossesBeaten`, `EnemyReward` to the client, respawn timer. Also sets `Gems`/`BossesBeaten` defaults, Gems leaderstat and player max health.

## Settings you can change
- `AGGRO = 70`, `PLAYER_REACH = 6.5`, `WINDUP = 0.45`
- Knockback: grunt 0.6, boss 0.2
- Everything else in [[Boxing Simulator/Scripts/AreaConfig|AreaConfig]]

## Talks to
`PlayerPunched` ← [[Boxing Simulator/Scripts/PunchRelay|PunchRelay]]; `EnemyReward` → [[Boxing Simulator/Scripts/CombatHUD|CombatHUD]]; hitboxes → [[Boxing Simulator/Scripts/EnemyClient|EnemyClient]]

## Notes
- The full code lives in Roblox Studio (open the script there).
-
