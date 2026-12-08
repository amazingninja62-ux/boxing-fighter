---
tags: [boxing-sim, script]
---
# EggConfig
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | ModuleScript |
| Location in Studio | `ReplicatedStorage.PetSystem` |
| System | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |

## What it does
All egg and pet settings + the weighted `Roll(eggName, rng)` function. **Edit this to change prices, odds, pets and rarity colours.**

## Settings you can change
- `Rarities` — Common / Rare / Epic / Legendary colours
- `Flying = true` on a pet makes it fly when following (Ice Dragon)
- `Pets` — Dog, Cat (Common, `Multiplier = 2`), Fox (Rare, `3`), Turtle (Epic, `4.5`)
- `MaxEquipped = 3` — pet slots
- `EquippedMultiplier(names)` — sum of equipped pets' multipliers (1 if none) — used by PetInventory
- `BestMultiplier(petsFolder)` — highest owned multiplier (no longer used for punches)
- `FormatMultiplier(m)` — "2", "4.5"
- `Eggs.Basic` ("Egg 1") — `Cost = 25`, chances 40/40/15/5
- `Eggs.Frost` ("Egg 2") — `Cost = 2500`: Penguin 45 (x6), Seal 35 (x8), Polar Bear 17 (x12), Ice Dragon 3 (x25)
- `Eggs.Mystic` ("Egg 3") — `Cost = 25000`: Bat 45 (x15, flies), Owl 35 (x20), Unicorn 17 (x30), Kitsune 3 (x60)
- `Eggs.Champion` ("Egg 4") — `Cost = 250000`: Kangaroo 45 (x45), Gorilla 35 (x60), Lion 17 (x90), Phoenix 3 (x180, flies)
- `EggOrder = { Basic, Frost, Mystic, Champion }`
- `EggOrder` — egg order for the Pet Dex; `PetSource(petName)` → egg key, chance

## Talks to
Used by `EggHatching`, `EggPanelClient`, `EggHatchClient`, `PetInventory`, `PetsInventoryClient`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
