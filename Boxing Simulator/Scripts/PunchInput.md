---
tags: [boxing-sim, script]
---
# PunchInput
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] |

## What it does
Left click / tap → next punch in the jab→cross→hook combo. Plays the animation locally, tells the server, shows the **+N popup** (N = `PunchMultiplier`) with the glove icon from `PetSystem.GloveIcon`. Also plays other players' punches.

## Settings you can change
- `COOLDOWN = 0.28` s between punches
- `COMBO_RESET = 1.0` s idle → back to jab
- Popup size `SIZE = 0.42`, white text, navy outline

## Talks to
`PunchAnimator`, `PunchRemote`, `PetSystem.GloveIcon`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
