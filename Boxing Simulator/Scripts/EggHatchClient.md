---
tags: [boxing-sim, script]
---
# EggHatchClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |

## What it does
Plays the hatch animation: dim screen → big egg(s) wobble → white flash → pets revealed with name, rarity, chance and punch multiplier ("x3 Punches") → fade. Shows 'Need X more punches!' when the server says so.

## Settings you can change
- `WOBBLE_TIME = 1.6` s, `SHOW_TIME = 2.4` s
- Size (fraction of screen height, `SizeConstraint = RelativeYY`): `slotSize` 0.74 (1 egg) / 0.56 (3 eggs); `CENTER_Y = 0.4`; egg camera distance is calculated to fit the whole model: `setupViewport(vp, model, fit)` with egg fit 1.08, pet fit 0.9 (1 = just fits)
- `FACE_TIME = 0.6` s then all pets spin together at `SPIN_SPEED = 2.2` rad/s

## Talks to
`HatchResult` ← `EggHatching`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
