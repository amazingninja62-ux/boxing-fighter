---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R27 Slide Hub Tutorial
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R27 Slide Hub Tutorial.png]]

**Type:** image (in-game scene, full HUD) · **Sent:** 2026-12-07 · **Request:** "add these ones aswell" (batch of 8, R25–R32)

## What's in it
A bright stud hub: water slides (locked x10 / x20 / x25 / x100 Slide), an EGGS area with 5 eggs and four **TOP** leaderboards (Slide, Robux, Rebirths, Playtime), a purple **portal** (World 1 locked: slide with 100M), and a row of buyable swim tubes ("+1 Slide Equipped", "+4.4K Slide BEST IN WORLD SOLD OUT ⓡ89"). HUD: **Tutorial (4/6) — Buy a New Tube** stud banner at the top, white chevron path on the floor leading to the tubes, big centre-bottom **417 Slide / x1 Multiplier / Level 30 13/24** bar, rebirths + trophies top-left, **Friend Boost +0%** bottom-left.

## How it would work in Roblox
- **Tutorial**: list of steps; banner shows the current one; a path of arrow `Part`s (or a `Beam` with arrow texture) leads to the target.
- Main stat bar centred at the bottom instead of a side panel.
- **Friend Boost**: +X% per friend in the server (`Player:IsFriendsWith`).

## Research
Couldn't identify the exact game. It's the same "+1 / Slide" simulator format sold as complete kits (rebirth with a permanent multiplier, Wins-unlocked step boosts, treadmills with multipliers) — [BuiltByBit: +1 Slide Speed Obby Escape](https://builtbybit.com/resources/1-slide-speed-obby-escape.114868/).

## Takeaways for Boxing Simulator
- Add a **6-step tutorial** with an arrow path on the ground: punch → buy Area 1 → hatch egg → equip pet → beat a thug → rebirth.
- **Friend Boost** (+10% punches per friend in server) is cheap and encourages inviting friends.
- Our leaderboards plan (R14) can sit next to the eggs like here.

## Related
- [[Boxing Simulator/Systems/Map & World|Map & World]] · [[Boxing Simulator/Systems/Style Guide|Style Guide]]
