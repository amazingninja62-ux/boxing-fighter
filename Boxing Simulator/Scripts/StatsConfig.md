---
tags: [boxing-sim, script]
---
# StatsConfig
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Stats|Stats]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | ModuleScript |
| Location in Studio | `ReplicatedStorage` |
| System | [[Boxing Simulator/Systems/Stats|Stats]] |

## What it does
List of stats (`Order`, `Stats`), cost formula `Cost(id, level) = floor(Base × Growth^level)`, and helpers used by other scripts: `DamageMult`, `ExtraHealth`, `WalkSpeed`, `PunchMult`, `GemMult`, `Effect`.

## Settings you can change
- Per stat: `Per` (bonus per level), `Base`, `Growth`, `Max`, `Color`, `Icon`

## Talks to
Used by AreaConfig, RebirthConfig, EnemyManager, StatUpgrades, StatsClient.

## Notes
- The full code lives in Roblox Studio (open the script there).
- Added 2026-12-06.
