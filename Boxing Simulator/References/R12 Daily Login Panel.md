---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R12 Daily Login Panel
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R12 Daily Login Panel.png]]

**Type:** image (UI panel) · **Sent:** 2026-12-07 · **Request:** "create a reference image folder … add all of these photos into a reference folder" (batch of 14, R11–R24)

## What's in it
A **Daily Login** window: calendar "31" icon, blue header with diagonal shine, red X. Text: "Login every day for insane rewards! Miss a day and it resets!". 7 cards — Day 1 CLAIM (+5 Wins), Day 2 gift (+500K Speed + x2 Wins 15m, "OP!" tag), Day 3 trophy, Day 4 x2 Speed 30 min ("SUPER OP!"), Day 5 +10M Speed, Day 6 +500K Wins, and a **tall Day 7** card with stacked gifts (x2 Speed & Wins 30 min, "ULTRA OP!"). Bottom: green **Skip Day ⓡ29**, "Reward Ready!", orange **Unlock All ⓡ149**.

## How it would work in Roblox
- Save `LastClaimDay` (days since epoch, from `os.time()`) and `Streak` in the DataStore. On claim: if today = last + 1 → streak + 1, if today > last + 1 → streak resets to 1.
- 7 card frames in a grid, the 7th spanning two rows. Card colours alternate blue / pink / purple with a radial-burst background image.
- Timed boosts (x2 for 15/30 min) = a `BoostUntil` attribute the server checks when giving punches/gems.

## Research
Roblox's official **Engagement Rewards** feature package supports daily login streaks and time-played rewards out of the box — [Roblox Creator Docs](https://create.roblox.com/docs/resources/feature-packages/engagement-rewards). DevForum developers disagree on how much streaks help (one A/B test saw no playtime gain; others suggest a 7-day streak and some way to keep a streak after a miss) — [DevForum thread](https://devforum.roblox.com/t/do-daily-rewards-actually-keep-players-retention/3556728). Some writers argue rewards inside the play session beat login bonuses for retention — [RoWatcher](https://rowatcher.com/news/reward-schedules-in-roblox-why-daily-login-bonuses-backfire).

## Takeaways for Boxing Simulator
- Add a **7-day Daily Rewards** panel: Punches → Gems → a pet → 2x Punches 15 min → more Gems → 2x Gems → big Day 7 reward (rare pet or 2x everything 30 min).
- Big tall Day 7 card + "OP!" stickers sell the streak.
- Our `PlayerData` save can hold `Streak` and `LastClaimDay` easily.

## Related
- [[Boxing Simulator/Systems/Saving|Saving]] · [[Boxing Simulator/Systems/Style Guide|Style Guide]]
