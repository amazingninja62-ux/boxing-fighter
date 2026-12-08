---
tags: [boxing-sim, script]
---
# AreaConfig
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | ModuleScript |
| Location in Studio | `ReplicatedStorage` |
| System | [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]] |

## What it does
The data for all 10 areas: name, grunt + boss enemy names, gate price, floor/wall/accent colours. Functions: `Stats(n, isBoss)` (health, damage, gems, speed, range, cooldown, respawn), `PlayerDamage(player)` (10 × pets × rebirths), `PlayerMaxHealth(bossesBeaten)` (100 + 50 each), `Bounds(n)`, `AreaAt(pos)`, `Format(n)`.

## Settings you can change
- `START = 128`, `LENGTH = 88`, `HALF_WIDTH = 48`
- `Areas[n]` — names, `Price`, colours
- Stat formulas in `Stats`

## Talks to
Used by EnemyManager, EnemyClient, CombatHUD, AreaGateClient.

## Notes
- The full code lives in Roblox Studio (open the script there).
-
