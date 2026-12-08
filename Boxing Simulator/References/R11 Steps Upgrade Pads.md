---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R11 Steps Upgrade Pads
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R11 Steps Upgrade Pads.png]]

**Type:** image (in-game scene) · **Sent:** 2026-12-07 · **Request:** "create a reference image folder … add all of these photos into a reference folder" (batch of 14, R11–R24)

## What's in it
Two rows of glowing pads on a raised stud platform. Each pad has a floating label: **+1/Steps, +2, +4 … +2K/Steps** and a requirement (**0 Wins … 750K Wins Required**). The unlocked pad is **green**, locked ones are **red**. One locked pad shows a **SKIP ⓡ9** Robux option. Blue chevron arrows on the floor lead along the row.

## How it would work in Roblox
- Each pad = a `Part` with a `BillboardGui` (gain + requirement). On touch, the server checks the player's Wins and sets their gain-per-step.
- Colour each pad on the client from the player's own stats (green = owned, red = locked).
- "Skip" = a Developer Product (`MarketplaceService:PromptProductPurchase`) handled in `ProcessReceipt`.
- Doubling values (+1, +2, +4 …) with steep requirement jumps make a clear ladder.

## Research
Couldn't identify the exact game. Similar "+1 Speed" step/treadmill games (e.g. +1 Speed Keyboard Escape) use the same loop: steps raise speed, Wins are banked at the end of stages, and rebirths reset speed level for a permanent multiplier — [allthings.how guide](https://allthings.how/1-speed-keyboard-escape-how-to-build-speed-farm-wins-and-rebirth/), [Pro Game Guides](https://progameguides.com/roblox/1-speed-keyboard-escape-beginners-guide/).

## Takeaways for Boxing Simulator
- A **punch-power pad row** ("+2/Punch, 500 Gems Required") in the spawn would be a visible, walk-up alternative to the Stats page.
- Green/red owned/locked colouring per player is cheap and very readable — reuse it for gates and egg stands.
- If we ever add Robux, a small "SKIP" price on locked items is the common pattern.

## Related
- [[Boxing Simulator/Systems/Stats|Stats]] · [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]]
