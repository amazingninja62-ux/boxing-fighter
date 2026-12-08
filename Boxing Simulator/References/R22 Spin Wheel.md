---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R22 Spin Wheel
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R22 Spin Wheel.png]]

**Type:** image (UI) · **Sent:** 2026-12-07 · **Request:** "create a reference image folder … add all of these photos into a reference folder" (batch of 14, R11–R24)

## What's in it
A big **prize wheel** with 8 coloured slices and chances: 2x Win Potion 10%, +1 Spin? 20%, OP Pet x100 1%, 2x Fat Potion 15%, 2M Fat 15%, 200 Wins 30%, Rebirth 3%, Level Up 6%. Stud-textured slices. Buttons: **+1 Spins ⓡ29**, green **Spin (0)**, rainbow **+10 Spins ⓡ199**. Hint: "Head to Stage 1 and break the walls!".

## How it would work in Roblox
- Server picks the prize by weighted random, then the client spins the wheel (`Rotation` tween with ease-out) to land on that slice — never let the client choose.
- Free spins on a timer (see R23), extra spins as Developer Products.

## Research
Couldn't identify the exact game (the "Fat" prizes suggest a fat/eating simulator like R21).

## Takeaways for Boxing Simulator
- A **Spin Wheel** with Punches, Gems, potions and a 1% rare pet; 1 free spin every ~15 min of play.
- Show the % on each slice — players like knowing the odds (we already show odds on eggs).

## Related
- [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · [[Boxing Simulator/Systems/Stats|Stats]]
