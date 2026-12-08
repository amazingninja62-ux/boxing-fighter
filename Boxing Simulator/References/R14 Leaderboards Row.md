---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R14 Leaderboards Row
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R14 Leaderboards Row.png]]

**Type:** image (in-game scene) · **Sent:** 2026-12-07 · **Request:** "create a reference image folder … add all of these photos into a reference folder" (batch of 14, R11–R24)

## What's in it
Four big framed leaderboards in a row at spawn: **Most Rebirths** (purple), **Most Playtime** (green), **Top Speed** (blue), **Most Wins** (orange). Each frame is studded with a pillar frame, and the **#1 player's avatar** stands on top with their name. Brick pillars and sunflowers between them on a green checker floor. Top of screen: a **LEVEL UP!** banner ("Level 11 • Speed 24 → 26") and a tutorial hint "Get three more wins".

## How it would work in Roblox
- Global leaderboards = `OrderedDataStore` per stat (`SetAsync` on save, `GetSortedAsync(false, 10)` every ~60 s), shown on a `SurfaceGui`.
- #1 avatar on top: `Players:CreateHumanoidModelFromUserId(userId)` placed on a pedestal.
- Tutorial hints = a top-of-screen banner driven by the player's progress ("Punch 25 times", "Hatch your first egg").

## Research
Couldn't identify the exact game. Global leaderboards in Roblox are normally built with `OrderedDataStore` — [Roblox Creator Docs: OrderedDataStore](https://create.roblox.com/docs/reference/engine/classes/OrderedDataStore).

## Takeaways for Boxing Simulator
- Add **4 stud-framed leaderboards** at spawn: Most Punches, Most Rebirths, Most Gems, Bosses Beaten (or Playtime), with the #1 avatar on top.
- Add a **tutorial hint banner** ("Punch to earn Punches!", "Hatch an egg", "Buy Area 1") for new players.

## Related
- [[Boxing Simulator/Systems/Saving|Saving]] · [[Boxing Simulator/Systems/Map & World|Map & World]]
