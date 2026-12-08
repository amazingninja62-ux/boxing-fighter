---
tags: [boxing-sim, script]
---
# EggHatching
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |

## What it does
Opens eggs when a client asks (OPEN 1 / OPEN 3). Checks the player is within range of that egg stand and can afford it, rolls pets with `EggConfig.Roll`, adds them to the player's `Pets` folder, sends results back.

## Settings you can change
- `MAX_DISTANCE = 22` studs
- `HATCH_COOLDOWN = {[1]=3.4, [3]=3.8}` s (see Bug B1)
- Finds the stand by its `Egg` attribute

## Talks to
`HatchRequest` ← `EggPanelClient`; `HatchResult` → `EggHatchClient`; uses `EggConfig`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
