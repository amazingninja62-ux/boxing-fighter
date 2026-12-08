---
tags: [reference, map, style, ui]
type: image (game screenshot)
source: unknown Roblox strength/pet simulator ("Go to the battle!", World 2)
date-added: 2026-12-03
---
# R05 Terraced Spawn Cliffs
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

![[R05 Terraced Spawn Cliffs.png]]

## What's in it
A spawn hub surrounded by **stepped, terraced cliffs** of orange-red studded dirt with **green grass tops** and **blocky trees**. In the hub: a purple **World 2 portal**, a **Boss Shop**, eggs on stands, a big white arrow pointing the way, and a tutorial banner **"Go to the battle!"**. HUD at the bottom: **"221 Strength"**, a **Level 4** XP bar (116/121), "150% Crit Damage / 10% Critical / Multiplier: x1", and a **Special attack (E)** button. "TOP MAX" sign in the corner.

## Breakdown — how it would work in Roblox
- **Layout:** the spawn is a bowl; terraces step up and back so players can't leave. Paths lead to features.
- **Style:** big studded blocks, thin grass layer on dirt, voxel trees, bright saturated colours, no harsh shadows.
- **Mechanics seen:** Strength stat, Levels/XP, crit chance/damage, multipliers, special attack, bosses, multiple worlds, eggs.
- **UI:** centred tutorial banner + a **guide arrow** on the ground; bottom-centre stat + XP bar; ability button with keybind.
- **Scripting ideas:**
  - Terrain from a height grid: distance from the play area → terrace tier → height (we did this).
  - Guide arrow: a Beam/arrow part pointing at the next objective.
  - Levels: XP attribute + level formula; XP bar = `Frame` width scaled to XP/required.

## Research
- **Game:** not confirmed — searches for its eggs/features (Celestial Egg, Chaos Egg, Fuse Machine, Boss Shop, World 2) didn't find an exact match.
- **Same genre (strength / punch simulators):**
  - *Punch Wall for Eggs* — build strength, break walls, the last wall drops a boss egg that unlocks the next world's portal. Source: https://allthings.how/punch-wall-for-eggs-explained-roblox-s-wall-smashing-egg-hunt/
  - *+1 Strength Per Punch* — punch dummies to gain strength, unlock zones, break walls. Source: https://roblox.com/games/128602654120186
  - *Strength Simulator* — rebirths, auto-train, auto-hatch, pet upgrades. Source: https://www.roblox.com/games/2545694703/Strength-Simulator
- **Fuse machines** (seen in the hub) are a common pet-sim feature: combine several duplicate pets into a better pet/egg. Source: https://allthings.how/roblox-steal-an-egg-full-fuse-machine-guide/

## Takeaways for Boxing Simulator
- ✅ Terraced cliffs + trees make the spawn feel like a real place.
- Add a **guide arrow + "Go to…" banner** for new players (e.g. "Hatch your first pet!").
- Our "Punches" could become **Strength** with levels/multipliers later.
- Ideas for later: **portal to the next world**, **boss fights**, **fuse machine**, **special attack** with E.

## What we built from it
Terraced, mostly-dirt cliffs with grass tops, trees and decorations. → [[Boxing Simulator/Systems/Map & World|Map & World]]

## Related systems
- [[Boxing Simulator/Systems/Map & World|Map & World]] · [[Boxing Simulator/Systems/Style Guide|Style Guide]] · [[Boxing Simulator/Game Idea|Game Idea]]
