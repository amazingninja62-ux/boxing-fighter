---
tags: [boxing-sim, leaderboards]
---
# Leaderboards
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Inspired by [[Boxing Simulator/References/R14 Leaderboards Row|R14]] / [[Boxing Simulator/References/R29 Rebirths Trophies Heat Boards|R29]]

**Status:** ✅ built (2026-12-07). Global boards need DataStores (published game, or Studio API access on).

The boards stand **inside the spawn oval on the west side** (x −84, z 8–60), facing the middle (the old separate corner was removed 12-07 5:45 pm). Four stud-framed boards: **Most Punches, Most Gems, Robux Spent, Most Rebirths**, top 10 each (gold/silver/bronze rows) and the #1 player's avatar on a gold pedestal on top.

Script `Leaderboards` (server): every 60 s writes each player's value to `LB_<Stat>_v1` OrderedDataStores and reads the top 10. If DataStores are off it shows the players in the server (refresh every 10 s).
**Robux Spent:** `Purchases` script — ProcessReceipt (add Developer Products to its `PRODUCTS` table) and game-pass prompts add to the saved `RobuxSpent` attribute.
