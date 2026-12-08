---
tags: [boxing-sim, script]
---
# DevPanel
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Dev Panel|Dev Panel]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Dev Panel|Dev Panel]] |

## What it does
Red DEV button (bottom-left) → panel with amount box, Add, +100/+1K/+10K and Reset to 0, plus **Give Pets**: x1/x5/x10 amount, a scrolling grid of every pet (3D icon, name, boost, rarity border; from `EggConfig.EggOrder`) and **Remove All My Pets** (click twice). Only builds if the player's `IsDev` attribute is true.

## Settings you can change
- Quick buttons table `quick`

## Talks to
`DevAddPunches`, `DevGivePet` → `DevTools`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
