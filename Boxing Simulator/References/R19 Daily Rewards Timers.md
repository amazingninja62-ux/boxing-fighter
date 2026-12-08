---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R19 Daily Rewards Timers
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R19 Daily Rewards Timers.png]]

**Type:** image (UI panel) · **Sent:** 2026-12-07 · **Request:** "create a reference image folder … add all of these photos into a reference folder" (batch of 14, R11–R24)

## What's in it
A **DAILY REWARDS** panel with a lime header, calendar icon, **ALL CLAIM** and red X. Cards on a **stud-textured** background: Day 1 2X Power potion 10 min (CLAIM), Day 2 Prisma pet ("10% better"), Day 3 +400 Diamonds, Day 4 2X Win potion, Day 5 2X Luck potion, Day 6 +1K Diamonds, tall rainbow Day 7 **Prisma Relic**. Locked days show a pink countdown timer (02:12:51 … 122:12:51).

## How it would work in Roblox
- Like R12 but each day unlocks on a **timer** instead of a calendar date, so the countdown is always visible.
- Stud texture: a tiled `ImageLabel` (ScaleType Tile) over the card colour — or our `StudBackground` module.
- Potions = timed boosts stored as `BoostUntil` timestamps.

## Research
Roblox's official **Engagement Rewards** feature package supports daily login streaks and time-played rewards out of the box — [Roblox Creator Docs](https://create.roblox.com/docs/resources/feature-packages/engagement-rewards). DevForum developers disagree on how much streaks help (one A/B test saw no playtime gain; others suggest a 7-day streak and some way to keep a streak after a miss) — [DevForum thread](https://devforum.roblox.com/t/do-daily-rewards-actually-keep-players-retention/3556728). Some writers argue rewards inside the play session beat login bonuses for retention — [RoWatcher](https://rowatcher.com/news/reward-schedules-in-roblox-why-daily-login-bonuses-backfire).

## Takeaways for Boxing Simulator
- When we add Daily Rewards, use **countdown timers** on locked days and our **stud pattern** behind the cards (matches our buttons).
- **Potions** (2x Punches / 2x Gems / 2x Luck for 10 min) are a great reward type for us.

## Related
- [[Boxing Simulator/Systems/Style Guide|Style Guide]] · [[Boxing Simulator/Systems/Saving|Saving]]
