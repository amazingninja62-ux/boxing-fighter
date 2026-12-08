---
tags: [boxing-sim, rebirths]
---
# Rebirths

> **2026-12-07:** new page and symbol — two white chasing arrows (spin faster when you can rebirth), stud header, **Before → After** boxes, what resets / what stays, stud progress bar. Inspired by [[Boxing Simulator/References/R13 Rebirth Before After Panel|R13]], [[Boxing Simulator/References/R16 Rebirth Panel Power|R16]], [[Boxing Simulator/References/R24 Stud Rebirth Panel|R24]].
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ Working (added 2026-12-04). ⚠️ Not saved yet (see [[Boxing Simulator/Bugs|Bugs]] B2).

Spend punches to **rebirth**: your punches reset to 0, but every punch is worth more forever.

## Rules
| | |
|---|---|
| Cost of next rebirth | `10,000 × (rebirths + 1)²` → 10k, 40k, 90k, 160k, 250k… |
| Boost | **+50% per rebirth** → x1, x1.5, x2, x2.5, … |
| Resets | Punches → 0 |
| Keeps | Pets (owned + equipped), Pet Dex, unlocked areas |

**Punches per click = equipped pets' boost × rebirth boost.** Example: Ice Dragon (x25) + 2 rebirths (x2) = **50 per punch**.
The +N popup shows the combined number.

## How it looks
- Pink **Rebirth** button with red/white circular arrows (style from [[Boxing Simulator/References/R10 Rebirth Button|R10]]), under the Pets button (left side). Press **B** too.
- A tilted **progress %** on the top-right corner (e.g. "96%"); it turns **green and pulses** at 100% when you can rebirth.
- Panel (same style as the Pets page): "Rebirths: N", "Punch Boost: x1 → x1.5", cost with the glove icon, a **progress bar** (pink, green when full, "6,500 / 10,000"), "Resets your punches. Keeps your pets & areas.", big **REBIRTH** button (grey until affordable).
- Click **REBIRTH** → "SURE? CLICK AGAIN" (3 s) → click again to rebirth. Not enough → red "Need X more punches!"
- Success: panel closes, gold flash, big **REBIRTH!** text, "Rebirth 1 • Punches x1.5", confetti.
- **Leaderboard** (player list, top-right): **Punches** and **Rebirths** (`leaderstats`).

## How to change things
- Cost / boost: `ReplicatedStorage.RebirthConfig` → `BaseCost`, `BonusPerRebirth`, `Cost()`, `Multiplier()`.

## Scripts
| Script | Where | Job |
|---|---|---|
| [[Boxing Simulator/Scripts/RebirthConfig|RebirthConfig]] | ReplicatedStorage (ModuleScript) | Costs, boost, `PunchGain(player)`, number formatting |
| [[Boxing Simulator/Scripts/Rebirths|Rebirths]] | ServerScriptService | Rebirth requests, `Rebirths` / `RebirthMultiplier` attributes, leaderstats |
| [[Boxing Simulator/Scripts/RebirthClient|RebirthClient]] | StarterPlayerScripts | Button, panel, celebration |
| `RebirthRequest` | ReplicatedStorage (RemoteFunction) | Client asks to rebirth → `(true, newCount)` or `(false, punchesNeeded)` |
| [[Boxing Simulator/Scripts/PunchRelay|PunchRelay]] | ServerScriptService | Adds `RebirthConfig.PunchGain(player)` per punch |

## Related
- [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]] · [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]

## My notes
-
