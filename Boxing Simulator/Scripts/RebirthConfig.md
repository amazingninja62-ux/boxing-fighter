---
tags: [boxing-sim, script]
---
# RebirthConfig
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Rebirths|Rebirths]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | ModuleScript |
| Location in Studio | `ReplicatedStorage` |
| System | [[Boxing Simulator/Systems/Rebirths|Rebirths]] |

## What it does
All rebirth numbers: `Cost(rebirths)` = `BaseCost × (rebirths+1)²`, `Multiplier(rebirths)` = `1 + BonusPerRebirth × rebirths`, `PunchGain(player)` = `PunchMultiplier × RebirthMultiplier`, plus `Format` (commas) and `FormatMult`.

## Settings you can change
- `BaseCost = 10000`
- `BonusPerRebirth = 0.5`

## Talks to
Used by [[Boxing Simulator/Scripts/Rebirths|Rebirths]], [[Boxing Simulator/Scripts/RebirthClient|RebirthClient]], [[Boxing Simulator/Scripts/PunchRelay|PunchRelay]].

## Notes
- The full code lives in Roblox Studio (open the script there).
-
