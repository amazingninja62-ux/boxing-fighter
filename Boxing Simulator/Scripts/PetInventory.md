---
tags: [boxing-sim, script]
---
# PetInventory
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |

## What it does
Owns pet equipping. Keeps a per-player list of equipped pet names (max `EggConfig.MaxEquipped` = 3, duplicates allowed up to the owned count) and publishes it as the `EquippedPets` attribute (JSON) plus `PunchMultiplier` = sum of equipped boosts (1 if none). Handles `PetAction` requests: **Equip**, **Unequip**, **EquipBest** (top 3 by boost), **UnequipAll**, **Delete** (`amount`, clamped 1…owned) and **DeleteAll** (destroys the IntValue at 0; drops equipped copies you no longer own). Non-number amounts are rejected. Validates every name against `EggConfig.Pets`. Auto-equips newly hatched pets into free slots. Also keeps the **`Discovered`** attribute (JSON list of every pet type the player has ever had) for the Pet Dex.

## Settings you can change
- Slot count: `EggConfig.MaxEquipped`
- Boost rule: `EggConfig.EquippedMultiplier` (currently a sum)

## Talks to
`PetSystem.PetAction` ← [[Boxing Simulator/Scripts/PetsInventoryClient|PetsInventoryClient]]; watches `player.Pets` (filled by `EggHatching`); its `PunchMultiplier` is used by [[Boxing Simulator/Scripts/PunchRelay|PunchRelay]]; `EquippedPets` is read by [[Boxing Simulator/Scripts/PetFollowClient|PetFollowClient]].

## Notes
- The full code lives in Roblox Studio (open the script there).
-
