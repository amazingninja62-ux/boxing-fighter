---
tags: [boxing-sim, map]
---
# Map & World

> **2026-12-07:** spawn oval enlarged to 200 × 144 studs (centre 0, 34) with a new terrace ring; the sky box is invisible so the real sky + Terrain clouds show.
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ Built (spawn bowl). Area 1 beyond the gate is empty.

## Layout (top-down)
- **Spawn bowl:** an **oval** play area, widest at **±80 studs** east–west, from **z = −16** (north tip) down to the gate. Oval centre is z = 56.
- **North side:** the 4 egg stands in a row → [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]
- **South end:** the oval narrows into a **96-stud-wide neck** where the **Area 1 gate** sits (z 112–128) → [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]]
- **South of the gate:** a straight corridor (±48 studs wide) holding the **10 themed fighting areas** (z 128 → 1008), each with its own stud colours and props, a boss stage and a gate → [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]], [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]]. The old grass decorations south of the gate were removed and the floor/cliffs recoloured per area.
- **Spawn:** there is **no SpawnLocation**; Roblox drops players near the map centre (0, 0, 0), which is inside the bowl.

> Coordinates: −Z is north, +Z is south, −X is west (left when facing north).

## Floor — `Workspace.GroundPattern`
- Checkerboard of **8×8-stud** studded tiles (0.2 thick, top at y = 0), only inside the oval + corridor.
- Light green `RGB(145, 235, 60)` / dark green `RGB(105, 212, 40)`, Plastic, Studs on top.
- ~1,600 tiles. They are **Locked** so they can't be clicked by accident.

## Cliffs — `Workspace.BoundaryWalls/Cliffs`
- Blocky **terraced cliffs** curving around the north, west and east sides (style copied from a reference simulator game).
- Built from **8-stud cubes**: 3 terraces, 9 cubes deep; each step rises 2–3 cubes (**16–24 studs**), so players can't jump out.
- Mostly **dirt** (checker `RGB(138, 92, 55)` / `RGB(112, 72, 40)`) with a thin **2.5-stud grass layer** on top of each ledge.
- Only visible cubes are built (hidden inside blocks are skipped) → ~8,400 parts.
- **Gate pillars:** next to the gate the dirt is raised to the gate's full height (48) so the gate "connects to dirt".
- **Trees:** ~36 blocky trees on the top terrace — wood trunk `RGB(95, 62, 35)`, 3 stacked leaf blocks `RGB(80, 190, 45)` / `RGB(60, 160, 35)`.

## Decorations — `Workspace.BoundaryWalls/Decorations`
~560 small decorations on the ledges (purely visual, no collision): flower clusters (pink/yellow/white/purple/red/blue), studded bushes, grey rocks, grass tufts, red mushrooms with white spots.

## Sky & lighting
- **Solid baby-blue sky:** Roblox's sky image always fades to white, so a **`SkyBox` folder** of 6 huge Neon panels surrounds the map. Panel colour is `RGB(103, 138, 185)` — Neon brightens it to baby blue on screen. Delete the folder to get the normal sky back.
- Sun, moon, stars and sun rays are off. Atmosphere density / haze / glare = 0.
- **Shadows off** (`Lighting.GlobalShadows = false`), Ambient 170 grey, OutdoorAmbient 200 grey, EnvironmentDiffuseScale 0 — so cliff faces don't look grey/dark.
- The old **Baseplate** still exists but is invisible and non-collidable (the floor tiles are what players stand on).

## Leftovers / placeholders
- `Workspace.BoxingRings` — **empty folder**. The boxing rings (with punching bags and weight benches) were removed; folder kept for future rings.
- `Workspace.SizeReferenceDummy` — a default R15 dummy for checking sizes. Safe to delete.

## History of the map (short)
Started as a grey baseplate → grass → boxing rings in a circle → pairs → a line → side-by-side → boundary hills → cube walls → terraced cliffs → **oval bowl**. Full details in [[Boxing Simulator/Changelog|Changelog]].

## Related references
- [[Boxing Simulator/References/R01 Studded Checker Grass|R01 checker grass]]
- [[Boxing Simulator/References/R02 Wall Layout Sketch|R02 wall layout]]
- [[Boxing Simulator/References/R03 Grass and Dirt Block Wall|R03 grass/dirt wall]]
- [[Boxing Simulator/References/R05 Terraced Spawn Cliffs|R05 terraced cliffs]]
- [[Boxing Simulator/References/R06 Oval Spawn Bowl|R06 oval spawn]]

## Bugs
See [[Boxing Simulator/Bugs|Bugs]].

## My notes
- 
