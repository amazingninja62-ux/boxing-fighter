---
tags: [boxing-sim, script]
---
# StatsClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Stats|Stats]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Stats|Stats]] |

## What it does
Blue **Stats** button with a dumbbell icon and stud grid under the Rebirth button (**T** toggles), green "!" when you can afford something. Page: your gems, then one row per stat — icon tile, name, what it does, level `Lv n/max`, current bonus, and a green buy button with the gem cost (grey if too expensive, gold MAX). Closes when the Pets or Rebirth page opens.

## Settings you can change
- Button `UDim2.new(0, 14, 0.5, 132)`, panel width `W = 500`

## Talks to
`UpgradeStat` → [[Boxing Simulator/Scripts/StatUpgrades|StatUpgrades]]. Reads `Gems`, `Stat_*`.

## Notes
- The full code lives in Roblox Studio (open the script there).
- Added 2026-12-06.
