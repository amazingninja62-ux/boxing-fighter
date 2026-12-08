---
tags: [boxing-sim, script]
---
# PunchAnimator
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | ModuleScript |
| Location in Studio | `ReplicatedStorage` |
| System | [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] |

## What it does
The 3-hit combo poses and the per-frame animation. Each frame (PreSimulation, after the Animator) blends the arms to the punch pose (replacing the run swing) and adds the waist twist. Works with Motor6D and AnimationConstraint joints. R15 only.

## Settings you can change
- Poses table `COMBO` (jab / cross / hook, windup + strike)
- Timeline `T_WINDUP 0.07, T_STRIKE 0.07, T_HOLD 0.06, T_RECOVER 0.18`
- Guard pose `GUARD_L` / `GUARD_R`

## Talks to
Used by `PunchInput`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
