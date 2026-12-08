---
tags: [boxing-sim, script]
---
# GiveBoxingGloves
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] |

## What it does
Welds a red cartoon boxing glove (fist ball + darker thumb + white cuff) to each hand every time a character spawns. Massless, no collision.

## Settings you can change
- `SCALE = 0.8` — glove size (1 = original)
- `GLOVE_RED` (225,35,40), `THUMB_RED` (185,20,30), `CUFF_WHITE`
- Works for R15 (`LeftHand`/`RightHand`) and R6 (`Left Arm`/`Right Arm`)

## Talks to
Nothing — standalone.

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
