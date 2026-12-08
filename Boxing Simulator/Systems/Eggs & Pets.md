---
tags: [boxing-sim, pets]
---
# Eggs & Pets

> **2026-12-07:** eggs are now **Basic Egg, Frostbite Egg, Mystic Egg, Champion Egg** (new Blender models for the last three). Each egg also has a **Mystery** pet at 0.5% shown as **???**: Boxer Bunny x15, Frost Wolf x60, Void Dragon x150 (flies), Golden Griffin x500 (flies). `EggConfig.ChanceText` shows ??? for hidden chances.
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ All 4 eggs working (16 pets, smooth Blender models), equip (max 3) + follow + Pets page + Pet Dex done. ⚠️ Pets not saved.

## Egg stands — `Workspace.Incubators`
Four stands in a row on the **north side** of the spawn, numbered **1–4 left → right** (west → east), at x = −36, −12, 12, 36 and z = 10. (The models are still named `Incubator1`–`Incubator4`.)

Each stand has:
- a round tiered **`Pedestal`** model (foot, step with studs, column with neon band, top with neon glow + light) in the stand's accent colour
- a **floating glossy egg** about 2 studs above the pedestal (bottom at y 5.2) with a shine and **sparkles**; it **bobs, sways and slowly spins** (client-side, `EggStandFX`)
- the round pad parts in the stand's `Deco` model; no number plate
- **Egg 2 extras:** see-through **ice** shell with a glowing Neon `Core`, ice-crystal spikes around the pedestal, an `Orbit` model of 6 shards circling the egg (attributes `Radius`, `Speed`), snow particles
- a floating **cost + name** sign above the egg (hidden while the panel is open)
- a **round glowing pad** with an arrow in front — **stand on it to open the egg panel**. The real trigger is the invisible `OpenPad` block (8×8) so the detection code didn't change.
- `Base` is now an invisible anchor (still the PrimaryPart) so the stand pivot is unchanged.

| # | Egg | Egg colour | Accent | Status |
|---|---|---|---|---|
| 1 | **Egg 1** (key `Basic`) | cream | green | ✅ Working |
| 2 | **Egg 2** (key `Frost`) | icy blue, glowing | blue | ✅ Working (2,500) |
| 3 | **Egg 3** (key `Mystic`) | purple | purple | ✅ Working (25,000) |
| 4 | **Egg 4** (key `Champion`) | gold | gold | ✅ Working (250,000) |

## Basic Egg
- **Cost:** 25 punches each (**75** for 3)
- **Pets & odds:**

| Pet | Chance | Rarity | Punch boost |
|---|---|---|---|
| 🐶 Dog | **40%** | Common | **x2** |
| 🐱 Cat | **40%** | Common | **x2** |
| 🦊 Fox | **15%** | Rare | **x3** |
| 🐢 Turtle | **5%** | Epic | **x4.5** |

## Egg 2 (Frost)
- **Cost:** 2,500 punches each (7,500 for 3) — raised from 150 on 12-04

| Pet | Chance | Rarity | Punch boost |
|---|---|---|---|
| 🐧 Penguin | **45%** | Common | **x6** |
| 🦭 Seal | **35%** | Rare | **x8** |
| 🐻‍❄️ Polar Bear | **17%** | Epic | **x12** |
| 🐉 Ice Dragon | **3%** | Legendary | **x25** |

- Odds tested over 10,000 rolls: 45.3 / 35.0 / 16.7 / 3.0 % ✅
- Models: Penguin (blue scarf), Seal (red/yellow beach ball on its nose), Polar Bear (blue beanie with pompom), Ice Dragon (wings, glowing horn tips, crystal back spikes, glowing tail tip — **flies** when following you: hovers ~4.5 studs up and flaps its wings)
- Eggs are called **"Egg 1"** and **"Egg 2"** (`DisplayName`) until they get real names.

### Pet boosts (punch multipliers)
- Boosts come from your **equipped** pets (max **3**) and **add together**: Fox x3 + Dog x2 + Dog x2 = **x7**. Nothing equipped = x1.
- `PetInventory` (server) keeps the `PunchMultiplier` and `EquippedPets` attributes up to date; `PunchRelay` adds `PunchMultiplier` punches per punch.
- Shown on the egg panel (yellow "x2"), the hatch reveal ("x3 Punches"), the +N popup and the Pets page header ("Boost: x7").
- Change values in `EggConfig.Pets[...].Multiplier`; slot count in `EggConfig.MaxEquipped`.

- Odds were tested with 10,000 rolls: Dog 40.6%, Cat 39.7%, Fox 15.0%, Turtle 4.7% ✅
- Rarity colours: Common grey `RGB(200,200,210)`, Rare blue `RGB(80,170,255)`, Epic purple `RGB(190,100,255)`, Legendary gold `RGB(255,200,40)` (unused so far).

## Egg 3 (Mystic) — 25,000 punches
| Pet | Chance | Rarity | Punch boost |
|---|---|---|---|
| 🦇 Bat (flies) | **45%** | Common | **x15** |
| 🦉 Owl (wizard hat) | **35%** | Rare | **x20** |
| 🦄 Unicorn (rainbow mane) | **17%** | Epic | **x30** |
| 🦊 Kitsune (3 glowing tails) | **3%** | Legendary | **x60** |

## Egg 4 (Champion) — 250,000 punches
| Pet | Chance | Rarity | Punch boost |
|---|---|---|---|
| 🦘 Kangaroo (boxing gloves) | **45%** | Common | **x45** |
| 🦍 Gorilla (sweatband) | **35%** | Rare | **x60** |
| 🦁 Lion (crown) | **17%** | Epic | **x90** |
| 🔥 Phoenix (flies) | **3%** | Legendary | **x180** |

Odds tested over 10,000 rolls each: Egg 3 44.0 / 36.0 / 16.9 / 3.1 %, Egg 4 45.8 / 33.6 / 17.7 / 2.9 % ✅

## The pets
**Since 12-06 all 16 pets are smooth Blender models** (MeshParts), made in `Game Assets/BoxingSimPets.blend`, exported as `BoxingSimPets.fbx` and imported with Studio's Import 3D. Parts are named by role (Body, Light, Eye, Shine, Blush, Glow = Neon, Wing = flaps…) and coloured from `Game Assets/pet_colors.json`. The old blocky pets are backed up in `ServerStorage.OldBlockyPets`. Each pet ≈ 3–8k triangles (≈72k for all 16).
To change a pet: edit it in Blender → export FBX → Import 3D → ask Claude to swap it in.

Older notes (blocky versions):
Chunky "chibi" blocky models in `ReplicatedStorage.PetSystem.Pets` (redesigned 12-04): big heads, big black eyes with two white shines, pink blush. Each has an invisible `Root` PrimaryPart (bottom at y=0, facing −Z).
- **Dog** — tan, cream snout/belly/paws, dark floppy ears and brows, red collar with gold tag, wagging-up tail
- **Cat** — grey, white chest/muzzle/paws, pink nose and inner ears, forehead + back stripes, whiskers, green eyes, white tail tip
- **Fox** — orange, white cheeks/snout/chest, dark-tipped ears, dark legs, big bushy tail with white tip
- **Turtle** — light green, brown rim + layered green shell with plates, cream belly

## Equipping & following
- Up to **3** equipped pets (copies allowed, up to how many you own). Newly hatched pets **auto-equip** if a slot is free.
- Actions go through `PetSystem.PetAction` (RemoteFunction) → `PetInventory` on the server, which checks ownership and slots: `Equip`, `Unequip`, `EquipBest` (top 3 by boost), `UnequipAll`, `Delete` (removes an amount, clamped to what you own; unequips extras), `DeleteAll` (removes every copy of that pet).
- `EquippedPets` player attribute = JSON list, e.g. `["Turtle","Fox","Dog"]`.
- **Flying pets:** any pet with `Flying = true` in `EggConfig.Pets` (currently the Ice Dragon) hovers instead of hopping, leans into movement and flaps parts named `Wing` / `WingBone`.
- **Following:** `PetFollowClient` draws every player's equipped pets on each client at 0.75 size in `Workspace.ClientPets`: slots behind-left, behind-right and further behind; snapped to the ground with a raycast; hop + tilt while moving, gentle breathing when idle; face their movement direction.

## Opening eggs (the panel)
Styled after a reference simulator's egg UI:
- Big egg name across the top border of a dark see-through panel
- **2×2 grid**: each pet on a **paint-splash** in its rarity colour, with its name and a big coloured **%**
- Chunky **OPEN 1** (green) and **OPEN 3** (blue) buttons with the glove cost under each
- Keyboard shortcuts while on the pad: **E** = open 1, **R** = open 3
- Shrinks to fit small screens; hides during the hatch animation
- Stands 2–4 show a small "Coming Soon!" panel

## Hatch animation
1. Screen dims; the **egg(s) appear big** in the middle (sized by screen height: 74% for 1 egg, 56% each for 3 side by side)
2. Eggs **wobble** faster and harder for 1.6 s
3. **White flash** → pets pop out **facing the camera**, then after 0.6 s **all spin the same way at the same time**
4. Pet **name + rarity + chance + boost** shown for 2.4 s, then everything fades
Not enough punches → red **"Need X more punches!"** message, nothing is taken.

## Pets page (inventory)
- **Paw-print button** on the left side of the screen (or press **P**) opens the **Pets panel**.
- One card per pet type you own: 3D pet on a rarity-coloured circle, rarity, owned count ("x3"), name, yellow boost. Equipped pets get a green **EQUIPPED** tag (x2 if two copies) and green border, and are sorted first.
- Header: "Pets: N   Boost: xN". Bottom bar: **Equip Best** (bottom-left), "Equipped N/3", **Unequip All** (bottom-right).
- **All pets on the page spin together:** when the page opens every pet faces the screen, then they all turn at the same angle and speed.
- **Click a card → detail panel to the right** of the list (the list stays visible; the selected card gets a white border): big pet on a rarity glow, name, rarity, boost, "Owned / Equipped", **Equip / Unequip** (or "Slots Full"), **− [amount] +** with **Delete**, and **Delete All**. Both deletes show an **"Are you sure?"** screen with Yes / No. X closes the detail panel.
- **New pets:** red number badge on the button and **NEW!** tag on the card until you close the panel.
- **Tabs:** **Pets | Pet Dex** buttons in the top-right corner (orange = selected).

## Pet Dex
- Shows **every pet in the game**, grouped by egg (order from `EggConfig.EggOrder`), 4 cards per egg.
- **Collected** pets show normally with their name and boost. **Not collected** pets are a **black silhouette** with a big **"?"**, name "???" and boost "x?".
- Every card shows rarity, **chance %** and **which egg** ("Egg 1" / "Egg 2"). Footer: **"Collected N / 8"**.
- "Collected" = you've ever had it (server `Discovered` attribute, a JSON list) — deleting a pet doesn't remove it from the Dex. Not saved yet (B12).
- Script: `PetsInventoryClient` (StarterPlayerScripts).

## Where hatched pets go
- Stored on the player in a **`Pets` folder** of IntValues (e.g. `Pets/Dog = 3`).
- ⚠️ Pets **aren't saved** yet (B2). See [[Boxing Simulator/00 Start Here#What's next ⏭️|What's next]].

## How to change things
- **Price / odds / pets / rarities:** `ReplicatedStorage.PetSystem.EggConfig` (ModuleScript). Chances should add to 100.
- Adding egg #2: add an entry to `EggConfig.Eggs`, set the stand's `Egg` attribute to that name and clear `Locked`.

## Scripts involved
| Script | Where | Job |
|---|---|---|
| `EggConfig` | ReplicatedStorage.PetSystem | Eggs, pets, odds, rarity colours, `Roll()` |
| `HatchRequest` | PetSystem (RemoteEvent) | Client asks to open 1 or 3 eggs |
| `HatchResult` | PetSystem (RemoteEvent) | Server sends back the pets (or "need X more") |
| `EggHatching` | ServerScriptService | Checks distance (≤ 22 studs) + cost, cooldown 3.4 s / 3.8 s, rolls pets, stores them |
| `EggPanelClient` | StarterPlayerScripts | The pad detection + OPEN 1 / OPEN 3 panel |
| `EggHatchClient` | StarterPlayerScripts | The hatch animation + "need more" message |
| `PetsInventoryClient` | StarterPlayerScripts | Paw button + Pets page, detail view, Equip Best |
| `PetInventory` | ServerScriptService | Equip / unequip / equip best / delete; sets `EquippedPets` + `PunchMultiplier` |
| `PetAction` | PetSystem (RemoteFunction) | Pets page → PetInventory |
| `PetFollowClient` | StarterPlayerScripts | Draws everyone's equipped pets following them |
| `EggStandFX` | StarterPlayerScripts | Eggs bob / sway / spin; Egg 2's ice shards orbit |
| `GloveIcon` | PetSystem | Copy of the glove picture used in UIs |
| `Eggs` folder | PetSystem | Egg models (Basic, Egg2, Egg3, Egg4) |

## Related references
- [[Boxing Simulator/References/R07 Egg Panel Video|R07 egg panel video]]
- [[Boxing Simulator/References/R08 Egg Panel UI|R08 egg panel UI]]

## Bugs
See [[Boxing Simulator/Bugs|Bugs]].

## My notes
- 
