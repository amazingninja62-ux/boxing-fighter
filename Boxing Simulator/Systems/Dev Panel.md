---
tags: [boxing-sim, dev]
---
# Dev Panel
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ Working.

A testing tool for adding punches and **giving yourself any pet**.

## How to use
1. Click the red **DEV** button (bottom-left of the screen).
2. Type any amount (commas OK) and press **Add** or Enter — or use **+100 / +1K / +10K**.
3. **Reset to 0** sets your punches back to zero (handy for testing "not enough punches" messages).
4. **Give Pets:** pick how many per click (**x1 / x5 / x10**), then click any pet (each button has a little 3D icon, its name and boost, with a rarity-coloured border; grouped Egg 1 then Egg 2). Given pets count as hatched: they **auto-equip** into free slots and unlock in the **Pet Dex**.
5. **Remove All My Pets** (click twice to confirm) clears your whole Pets folder.

## Who can see it
- **Anyone playtesting inside Roblox Studio**
- In the live game: **only the game owner** (or the group owner if the game is owned by a group)
- Extra testers: add their Roblox **UserId** to `EXTRA_DEVS` at the top of the `DevTools` script
- The server re-checks every request, so normal players can't use it even with exploits.

## Scripts
| Script | Where |
|---|---|
| `DevTools` | ServerScriptService — sets the `IsDev` attribute, handles add requests |
| `DevPanel` | StarterPlayerScripts — the DEV button and panel |
| `DevAddPunches` | ReplicatedStorage (RemoteEvent) |
| `DevGivePet` | ReplicatedStorage (RemoteEvent) — `(petName, amount 1–100)` or `("__CLEAR__")` |

## Related references
- _none yet_

## Bugs
See [[Boxing Simulator/Bugs|Bugs]].

## My notes
- 
