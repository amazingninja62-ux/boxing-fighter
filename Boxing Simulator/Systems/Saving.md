---
tags: [boxing-sim, saving]
---
# Saving
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ built (2026-12-06) · ⚠️ not yet tested for real — Studio has API access off (B20).

## What's saved
One DataStore entry per player (`BoxingSim_PlayerData_v1`, key `Player_<UserId>`):
Punches · Gems · Rebirths · BossesBeaten · bought areas (1–10) · stat levels · pets (how many of each) · equipped pets · Pet Dex.

## When
- On join: load (3 tries). If it fails, the player plays normally but **isn't saved** that session, so a bad load can't wipe their save. A yellow ⚠ message tells them.
- Every **60 s**, when they **leave**, and when the **server shuts down**.

## Turning it on in Studio
Game Settings → **Security** → turn on **Enable Studio Access to API Services**, then press Play. (Published games save without this.) Studio playtests then use the real save, so Dev-panel punches will be saved too.

## Scripts
[[Boxing Simulator/Scripts/PlayerData|PlayerData]] (+ `ServerStorage.RestorePets` → [[Boxing Simulator/Scripts/PetInventory|PetInventory]]; Rebirths and AreaGateClient react to loaded values).

## My notes
-
