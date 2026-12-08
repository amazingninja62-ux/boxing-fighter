---
tags: [boxing-sim, script]
---
# Rebirths
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Rebirths|Rebirths]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Rebirths|Rebirths]] |

## What it does
Handles `RebirthRequest`: checks the player has enough punches for the next rebirth, sets Punches to 0 and adds a rebirth (one request at a time per player). Keeps the `Rebirths` and `RebirthMultiplier` attributes. Also creates **leaderstats** (Punches, synced from the attribute and rounded down; Rebirths).

## Settings you can change
- Costs/boost live in [[Boxing Simulator/Scripts/RebirthConfig|RebirthConfig]]

## Talks to
`RebirthRequest` ← [[Boxing Simulator/Scripts/RebirthClient|RebirthClient]]

## Notes
- The full code lives in Roblox Studio (open the script there).
-
