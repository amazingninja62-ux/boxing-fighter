---
tags: [reference, ui, pets]
type: video (3 s screen recording)
source: same game as R05 (unconfirmed)
date-added: 2026-12-03
---
# R07 Egg Panel Video
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

![[R07 Egg Panel Video.mp4]]

Still frame:
![[R07 Egg Panel Video (frame).png]]

## What's in it
The player walks up to the **Normal Egg** (a big egg on a small stand, price floating above). A **panel pops up** over the egg: title, a grid of 6 pets with coloured glows and chances (50%, 28%, 12%, 6%, 3%, 1%), "x1.5 … x10" boost numbers, and **OPEN 1** (green) / **OPEN 3** (blue) buttons with the cost (25 / 75) under each. A side box shows "x3 LUCK". Walking away hides the panel.

## Breakdown — how it would work in Roblox
- **Mechanics:** proximity-triggered UI → buy 1 or 3 eggs → hatch.
- **UI:** dark see-through panel with thick black border; pets shown in 3D (ViewportFrames) on rarity-coloured splashes.
- **Layout:** eggs are **large**, on simple stands, no glass case; cost + name float above.
- **Scripting ideas:**
  - Detect "near" by distance or by standing on a pad.
  - Pet pictures: `ViewportFrame` in a **ScreenGui** (not a BillboardGui — they don't render there) positioned over the egg with `Camera:WorldToViewportPoint`.
  - Server validates distance + cost before hatching.

## Research
- Game not identified (see [[Boxing Simulator/References/R05 Terraced Spawn Cliffs|R05]]). Egg-panel-on-approach is the standard pet-simulator pattern.

## Takeaways for Boxing Simulator
- ✅ Big eggs, pop-up panel, OPEN 1 / OPEN 3 with cost under each.
- Later: show **pet boosts** (×1.5 …) and a **luck** boost.

## What we built from it
Large eggs on pedestals; proximity panel with OPEN 1 / OPEN 3. → [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]

## Related systems
- [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]
