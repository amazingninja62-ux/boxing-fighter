---
tags: [reference, map, layout]
type: image (game screenshot)
source: same game as R05 (unconfirmed)
date-added: 2026-12-03
---
# R06 Oval Spawn Bowl
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

![[R06 Oval Spawn Bowl.png]]

## What's in it
A high view looking down into the spawn: green studded slopes curve around a **rounded hub** with purple paths, eggs on stands (Normal / Shock / Chaos / Celestial with prices 25 → 2,500), Fuse Machine, Boss Shop, Stage 1 sign, World 2 portal. HUD: "5.76K Strength", Level 12, "Multiplier: x3".

## Breakdown — how it would work in Roblox
- **Layout:** the playable area is an **oval/rounded bowl**; cliffs curve around it so there are no hard corners.
- **Build:** voxel ellipse — a cell is "inside" if `(x/a)² + ((z−c)/b)² < 1`; cliffs get taller the further a cell is from the oval.
- **Progression shown:** eggs in a row getting more expensive (25 → 2,500 → …); the first egg costs **25** (we copied that).

## Research
- Game not identified (see [[Boxing Simulator/References/R05 Terraced Spawn Cliffs|R05]]).

## Takeaways for Boxing Simulator
- Rounded spawn feels more natural than a rectangle.
- Eggs in a row with **rising prices** = clear progression at a glance.

## What we built from it
Oval spawn bowl (±80 × 144 studs), cliffs curving around, gate in the narrowing south neck. → [[Boxing Simulator/Systems/Map & World|Map & World]]

## Related systems
- [[Boxing Simulator/Systems/Map & World|Map & World]] · [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] · [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]]
