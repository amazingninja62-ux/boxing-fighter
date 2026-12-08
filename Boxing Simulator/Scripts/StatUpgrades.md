---
tags: [boxing-sim, script]
---
# StatUpgrades
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Stats|Stats]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Stats|Stats]] |

## What it does
Handles `UpgradeStat`: checks the stat exists, isn't maxed and you have the gems, then takes the gems and raises `Stat_<Id>`. Sets every player's `Stat_*` to 0 if missing and applies walk speed (16 + Speed bonus) on spawn and on level-up.

## Settings you can change
- All numbers live in [[Boxing Simulator/Scripts/StatsConfig|StatsConfig]]

## Talks to
`UpgradeStat` ← [[Boxing Simulator/Scripts/StatsClient|StatsClient]]

## Notes
- The full code lives in Roblox Studio (open the script there).
- Added 2026-12-06.
