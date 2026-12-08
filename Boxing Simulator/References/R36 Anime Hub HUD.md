---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R36 Anime Hub HUD
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R36 Anime Hub HUD.png]]

**Type:** image (UI) · **Sent:** 2026-12-07 · **Request:** "review these photos and only add the new ones to the reference photos fold..." (14 sent; 5 were repeats of R20–R24, 9 new: R33–R41)

## What's in it
A hub HUD from an anime fighting sim: a boss-spawn timer at the top, side buttons stacked on the left, glowing training pads in the world, and a bottom bar with the currency counters.

## How it would work in Roblox
- A global boss timer (server `workspace:SetAttribute("BossIn", t)`) that every client shows.
- Training pads are Touched zones that give a multiplier while the player stands on them.

## Research
Couldn't identify the exact game from the screenshot. This is a common simulator UI pattern (see R12, R19).

## Takeaways for Boxing Simulator
- A world-boss countdown at the top of the screen would give players a reason to gather. Our left-side button stack already matches this.

## Related
- [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]]
