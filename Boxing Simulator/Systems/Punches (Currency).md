---
tags: [boxing-sim, economy]
---
# Punches (Currency)
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ Working. ⚠️ Not saved.

## How it works
- **Punches** is the game's only currency. It's stored as a **player attribute**: `player:GetAttribute("Punches")`.
- Starts at **0** when a player joins.
- **Each punch = equipped pets' boost (added together, x1 if none) × rebirth boost** — see [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] and [[Boxing Simulator/Systems/Rebirths|Rebirths]], counted **on the server** (`PunchRelay`) so it can't be faked. Only counts while alive and at normal punch speed.
- Totals can end in .5 (Turtle x4.5); the counter rounds down.
- ⚠️ **Not saved** — resets to 0 every time a player rejoins (no DataStore yet). See [[Boxing Simulator/00 Start Here#What's next ⏭️|What's next]].

## Punch counter UI
- `StarterGui.PunchCounter` (ScreenGui, editable in Studio)
- Dark rounded panel on the **middle-right** of the screen: glove icon, small grey "Punches" title, big white number.
- Numbers get commas (`1,250`). The panel does a small bounce when the number goes up.
- Script inside: `PunchCounterScript` (listens for the `Punches` attribute changing).

## What punches buy (prices)
| Item | Cost | Note |
|---|---|---|
| Basic Egg ×1 | **25** | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |
| Basic Egg ×3 | **75** | |
| Area 1 | **250** | [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] |

## Testing
Use the [[Boxing Simulator/Systems/Dev Panel|Dev Panel]] to add or reset punches while testing.

## Related references
- [[Boxing Simulator/References/R04 Area Gate Sign|R04 gate sign (currency icon idea)]]

## Bugs
See [[Boxing Simulator/Bugs|Bugs]].

## My notes
- 
