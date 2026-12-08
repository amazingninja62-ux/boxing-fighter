---
tags: [boxing-sim, stats]
---
# Stats
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ working (2026-12-06). Gems finally have a use.

## What it is
A **Stats page** (blue dumbbell button on the left, or **T**) where you spend **💎 Gems** (from beating enemies) to level up 5 stats. Levels are saved.

| Stat | Each level | Max | First cost | Cost growth |
|---|---|---|---|---|
| 💪 Strength | +10% fight damage | 50 | 10 | ×1.40 |
| ❤️ Health | +25 max health | 50 | 10 | ×1.40 |
| 👟 Speed | +2 walk speed (base 32 = 2x) | 10 | 15 | ×1.70 |
| 🥊 Punch Power | +10% punches per click | 50 | 20 | ×1.45 |
| 💎 Gem Finder | +10% gems from fights | 30 | 25 | ×1.50 |

Cost of the next level = `floor(First cost × growth ^ current level)`.

## How it plugs in
- Fight damage = 10 × pets × rebirths × **Strength** (`AreaConfig.PlayerDamage`)
- Max health = 100 + 50 per boss + **Health** (`AreaConfig.PlayerMaxHealth`)
- Punches per click = pets × rebirths × **Punch Power** (`RebirthConfig.PunchGain`)
- Gems per kill × **Gem Finder** (EnemyManager)
- Walk speed set by `StatUpgrades`

## Scripts
[[Boxing Simulator/Scripts/StatsConfig|StatsConfig]] · [[Boxing Simulator/Scripts/StatUpgrades|StatUpgrades]] · [[Boxing Simulator/Scripts/StatsClient|StatsClient]] · [[Boxing Simulator/Scripts/StudBackground|StudBackground]]

## Related
[[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]] · [[Boxing Simulator/Systems/Rebirths|Rebirths]] · [[Boxing Simulator/Systems/Saving|Saving]]

## My notes
-

## Icons (2026-12-07)
Rows use drawn pixel icons from `ReplicatedStorage.PixelIcons`: Strength→Muscle, Health→Heart, Speed→Bolt, PunchPower→Glove, GemFinder→Gem + magnifier. They bob gently while the page is open. Gem costs use the faceted Gem icon.
