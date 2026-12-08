---
tags: [boxing-sim, script]
---
# AreaGuard
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] |

## What it does
Every 0.5 s checks each player's position; if they're past the gate of an area whose `Area<N>Unlocked` isn't set, moves them back 24 studs in front of that gate.

## Settings you can change
- Check interval `task.wait(0.5)`

## Talks to
Reads `AreaConfig.Bounds`, `Area<N>Unlocked`.

## Notes
- The full code lives in Roblox Studio (open the script there).
- Added 2026-12-06.
