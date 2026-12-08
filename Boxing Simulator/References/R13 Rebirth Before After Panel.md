---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R13 Rebirth Before After Panel
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R13 Rebirth Before After Panel.png]]

**Type:** image (UI panel) · **Sent:** 2026-12-07 · **Request:** "create a reference image folder … add all of these photos into a reference folder" (batch of 14, R11–R24)

## What's in it
A **Rebirth** window with a purple header and a red/blue circular-arrows icon. **Before → After** boxes: "⚡ Speed: x1" → "⚡ Speed: x2" (after text in a rainbow gradient), a big white arrow between. Red warning "Rebirth resets your levels!", an orange **Level 8/25** progress bar, green **Rebirth** and yellow **Skip ⓡ99** buttons.

## How it would work in Roblox
- Same data as our Rebirth panel, laid out as **Before / After** boxes so the gain is instant to read.
- Rainbow `UIGradient` on the "after" number makes the reward look exciting.
- Requirement shown as a level bar (they rebirth by level, we rebirth by punches).

## Research
Couldn't identify the exact game (a speed game from its "Speed" stat). Similar "+1 Speed" step/treadmill games (e.g. +1 Speed Keyboard Escape) use the same loop: steps raise speed, Wins are banked at the end of stages, and rebirths reset speed level for a permanent multiplier — [allthings.how guide](https://allthings.how/1-speed-keyboard-escape-how-to-build-speed-farm-wins-and-rebirth/), [Pro Game Guides](https://progameguides.com/roblox/1-speed-keyboard-escape-beginners-guide/).

## Takeaways for Boxing Simulator
- Restyle our Rebirth panel into **Before → After** boxes ("🥊 Punches x1.5 → x2") with a rainbow gradient on the new value.
- Keep the red one-line warning of what resets and the clear progress bar.

## Related
- [[Boxing Simulator/Systems/Rebirths|Rebirths]] · [[Boxing Simulator/Scripts/RebirthClient|RebirthClient]]
