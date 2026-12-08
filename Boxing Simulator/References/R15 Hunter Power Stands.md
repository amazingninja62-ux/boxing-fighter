---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R15 Hunter Power Stands
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R15 Hunter Power Stands.png]]

**Type:** image (in-game scene) · **Sent:** 2026-12-07 · **Request:** "create a reference image folder … add all of these photos into a reference folder" (batch of 14, R11–R24)

## What's in it
Two rows of character mannequins on red/purple pedestals under **HUNTER** wooden signs. Each shows a power gain and a Wins price ("+1 Power 1 Wins" … "+135 Power 1.75K Wins"); the owned one says **EQUIPPED**. A big yellow arrow points at the next one to buy. Players' power (💪 60) and LVL 150 shown above heads.

## How it would work in Roblox
- Each stand = a model + `BillboardGui` (gain, price) + `ProximityPrompt` or touch to buy/equip.
- Pointer arrow = a bouncing `BillboardGui` image placed over the cheapest item the player can't own yet.
- Equipping changes a multiplier attribute and the character look (accessory/clothing).

## Research
Couldn't identify the exact game (an anime "Hunter"-themed power simulator).

## Takeaways for Boxing Simulator
- **Glove shop stands**: buyable boxing gloves on pedestals (+punch power, priced in Gems), equipped glove recoloured on the player.
- The **"next goal" arrow** is a great onboarding trick — point it at the next egg/gate/glove.

## Related
- [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] · [[Boxing Simulator/Systems/Stats|Stats]]
