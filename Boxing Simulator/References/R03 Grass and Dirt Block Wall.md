---
tags: [reference, map, style]
type: image (game screenshot)
source: unknown Roblox game ("Pick your animal")
date-added: 2026-12-02
---
# R03 Grass and Dirt Block Wall
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

![[R03 Grass and Dirt Block Wall.png]]

## What's in it
A tall wall of **studded blocks**: brown **dirt** checkerboard below, bright **green grass** blocks on top that **drip down unevenly**. A wooden fence pen sits in front. Top of screen shows a "Pick your animal" title.

## Breakdown — how it would work in Roblox
- **Layout:** wall built from equal cubes (we used 8 studs). Each column gets a random grass depth (1–4 blocks) for the drip effect.
- **Style:** two dirt browns + two grass greens in a checker; studs on every visible face (`Front/Back/Left/Right/TopSurface = Studs`).
- **Lighting:** faces pointing away from the sun go grey — fixed with no shadows + higher Ambient / OutdoorAmbient.
- **Scripting ideas:** a column-by-column builder with a seeded `Random` so the drips stay the same when rebuilt.

## Research
- The exact game wasn't identified (searched "Pick your animal" + studded/Lego terms; no confident match).
- Stud-style blocky animals/props are common enough that asset packs exist for them (e.g. "Stud Animal" model packs on BuiltByBit) — shows this LEGO style is a popular niche. Source: https://builtbybit.com/resources/80-stud-animals-pack.115743/

## Takeaways for Boxing Simulator
- Grass-over-dirt studded blocks read instantly as "blocky simulator world".
- Lighting matters as much as colours — kill shadows so every face shows its true colour.

## What we built from it
Studded grass/dirt cube walls → evolved into the mostly-dirt terraced cliffs. → [[Boxing Simulator/Systems/Map & World|Map & World]]

## Related systems
- [[Boxing Simulator/Systems/Map & World|Map & World]] · [[Boxing Simulator/Systems/Style Guide|Style Guide]]
