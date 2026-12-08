---
tags: [boxing-sim, script]
---
# PetsInventoryClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |

## What it does
Builds the **Pets page**: an orange **paw-print** button on the left (P also toggles) opening a panel with one card per owned pet type (3D pet, rarity, count, boost, green EQUIPPED tag when equipped; equipped first, then best boost). Bottom bar: **Equip Best** (left), "Equipped N/3", **Unequip All** (right). Clicking a card opens a **detail panel to the right** of the list: big pet, rarity, boost, owned/equipped counts, Equip/Unequip (or Slots Full), **− [amount] + Delete**, and **Delete All**, each with an "Are you sure?" Yes/No screen. All pets on the page share one spin angle: they face the screen when the page opens (`FACE_TIME = 0.7`), then turn together (`SPIN_SPEED = 1.3`). New pets: red badge on the button + NEW! tag. **Pets | Pet Dex** tabs top-right: the Dex lists every pet by egg (`EggConfig.EggOrder`), uncollected ones as black silhouettes with "?", plus chance %, egg and "Collected N / 8" (reads the `Discovered` attribute).

## Settings you can change
- Panel size `W = 560`, `H = 470`; detail panel `DW = 300`, `GAP = 14`; card size 158×182 (`grid.CellSize`)
- `FACE_TIME`, `SPIN_SPEED` — the shared pet spin
- Button position `UDim2.new(0, 14, 0.5, 0)`, size 84×84
- `RARITY_ORDER` — sort tiebreak

## Talks to
Invokes `PetSystem.PetAction` → [[Boxing Simulator/Scripts/PetInventory|PetInventory]]. Reads `player.Pets`, the `EquippedPets` / `PunchMultiplier` attributes, `EggConfig`, `PetSystem.Pets` models.

## Notes
- The full code lives in Roblox Studio (open the script there).
-
