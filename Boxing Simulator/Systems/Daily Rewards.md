---
tags: [boxing-sim, daily]
---
# Daily Rewards
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Inspired by [[Boxing Simulator/References/R12 Daily Login Panel|R12]] / [[Boxing Simulator/References/R19 Daily Rewards Timers|R19]]

**Status:** ✅ working (2026-12-07). Saved.

Calendar button (left, under Stats) or **J**; opens by itself when a reward is waiting. One claim per day (UTC). Miss a day → Day 1. After Day 7 a new week starts.

| Day | Reward |
|---|---|
| 1 | +500 Punches |
| 2 | +25 Gems |
| 3 | +2,500 Punches |
| 4 | 2x Punches for 15 min |
| 5 | +75 Gems |
| 6 | 2x Gems for 30 min |
| 7 | **MEGA:** Boxer Bunny pet + 300 Gems + 25,000 Punches + 2x Punches 30 min |

Scripts: `DailyConfig` (rewards + streak rules), `DailyRewards` (server, `DailyClaim`), `DailyRewardsClient`. Attributes `DailyStreak`, `LastDailyDay`, `BoostPunchesUntil`, `BoostGemsUntil`.

## Playtime rewards (added 2026-12-07)
Same panel, **Playtime** tab. Seconds played today (UTC) unlock 10 gifts:
| Min | Reward |
|---|---|
| 1 | +250 Punches |
| 3 | +10 Gems |
| 5 | 2x Punches 5 min |
| 8 | +1,000 Punches |
| 12 | +25 Gems |
| 18 | 2x Gems 10 min |
| 25 | +5,000 Punches |
| 35 | +50 Gems |
| 45 | 2x Punches 15 min |
| 60 | BIG BUNDLE: 150 Gems + 25K Punches |

- CLAIM ALL; resets at UTC midnight. `PlaytimeClaim` RF (arg = index or "all"); attributes `PlayDay`, `PlaySeconds`, `PlayClaimed` (JSON), all saved.
- Notifications: badge count on the Rewards button + tabs, top banner when a gift unlocks. Panel opens on the tab that has something waiting.
- References: [[Boxing Simulator/References/R33 Free Rewards Playtime Gifts|R33]] · [[Boxing Simulator/References/R37 Daily Rewards Claim All OP|R37]] · [[Boxing Simulator/References/R38 Playtime Rewards Timers|R38]] · [[Boxing Simulator/References/R40 Quests Weekly Gift Banner|R40]]
