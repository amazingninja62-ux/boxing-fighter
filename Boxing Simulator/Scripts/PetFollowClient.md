---
tags: [boxing-sim, script]
---
# PetFollowClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |

## What it does
Draws **every player's equipped pets** on this client (in a `Workspace.ClientPets` folder) from their `EquippedPets` attribute. Each pet takes a slot behind its owner, is snapped to the ground with a raycast (ignoring characters and pets), lerps smoothly, hops and tilts while moving, breathes gently when idle, and turns to face where it's going. Pets hide while the owner is dead and teleport if they fall more than 60 studs behind.

## Settings you can change
- `SCALE = 0.75` — pet size in the world
- `FLY_HEIGHT = 4.5`, `FLAP_SPEED = 9` — for pets with `Flying = true` (Ice Dragon): hover, lean, roll, wings (`Wing`/`WingBone` parts) flap around a shoulder hinge
- `SLOTS` — offsets behind the player: (−3.6, 0, 4.2), (3.6, 0, 4.2), (0, 0, 6.8)
- Follow speed `math.exp(-dt * 9)`, hop speed `t * 11`, hop height 0.9

## Talks to
Reads `EquippedPets` (set by [[Boxing Simulator/Scripts/PetInventory|PetInventory]]) and `PetSystem.Pets` models. No remotes.

## Notes
- The full code lives in Roblox Studio (open the script there).
-
