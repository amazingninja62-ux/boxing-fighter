---
tags: [boxing-sim, script]
---
# EggPanelClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |

## What it does
Builds the reference-style egg panel for each stand and shows it while the player stands on that stand's **OpenPad**. 2×2 pet grid (paint splash + 3D pet + name + yellow multiplier + %), OPEN 1 / OPEN 3 buttons with glove cost, E/R shortcuts. Hides during hatching; hides the egg's floating sign while open.

## Settings you can change
- Panel width `W = 420`, box height `BOX_H = 330`
- Splash shape table `SPLASH`
- Pad detection margin 0.5 studs

## Talks to
`HatchRequest` → `EggHatching`; `EggConfig`; `PetSystem.GloveIcon`

## Notes
- OPEN button costs are white with commas (e.g. 7,500).
- Hides the egg panel while the Pets page (`PetsInventory.Panel`) is open.
- The full code lives in Roblox Studio (open the script there). 
- 
