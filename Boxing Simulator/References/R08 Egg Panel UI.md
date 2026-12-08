---
tags: [reference, ui, pets]
type: image (game screenshot)
source: same game as R05 (unconfirmed)
date-added: 2026-12-03
---
# R08 Egg Panel UI
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

![[R08 Egg Panel UI.png]]

## What's in it
Close-up of the **Normal Egg** panel: huge white **"Normal Egg"** title overlapping the top border; 6 pets in a **3×2 grid** (frog, penguin, trophy, knight, car, dino), each on a **paint-splash** in its rarity colour, with a boost (**x1.5 … x10** + sword icon) and a big coloured **%** (50 / 28 / 12 / 6 / 3 / 1). Below: chunky **OPEN 1** (green) and **OPEN 3** (blue) buttons with thick black borders, and trophy-icon costs **25** / **75**.

## Breakdown — how it would work in Roblox
- **UI style:** dark translucent box, 4 px black border, title text with heavy black outline breaking the border, bold FredokaOne-style font.
- **Rarity language:** grey/white = common, blue = rare, purple = epic, gold = legendary — colour on both the splash and the %.
- **Splash:** a few overlapping circles + small dots in the rarity colour (cheap to build from Frames with UICorner).
- **Buttons:** solid colour + white→grey gradient, black outer stroke, white label with black outline.
- **Mechanics:** pets give **multipliers** (x1.5 … x10) to the main stat.

## Research
- Game not identified. Rarity colour order (grey → blue → purple → gold) is the common simulator convention.

## Takeaways for Boxing Simulator
- ✅ Panel style copied (2×2 grid for our 4 pets).
- Next: give each pet a **punch multiplier** and show it next to the % → needs a pet-equip system.
- Consider a **6-pet** egg later to fill the 3×2 layout.

## What we built from it
Restyled egg panel: big title, splashes, big %, chunky buttons with glove costs. → [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]

## Related systems
- [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · [[Boxing Simulator/Systems/Style Guide|Style Guide]]
