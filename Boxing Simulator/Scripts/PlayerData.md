---
tags: [boxing-sim, script]
---
# PlayerData
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Saving|Saving]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Saving|Saving]] |

## What it does
Loads each player's save on join and saves it every 60 s, when they leave and when the server shuts down. Retries 3 times. If the load fails, that player is **not** saved this session so nothing gets wiped. Sets `DataLoaded` and, if saving is off, `DataError` (shown in yellow by CombatHUD).

## Settings you can change
- `STORE_NAME = "BoxingSim_PlayerData_v1"` (change the version to start everyone fresh)
- `AUTOSAVE = 60` seconds

## Talks to
DataStore · `ServerStorage.RestorePets` → [[Boxing Simulator/Scripts/PetInventory|PetInventory]] · sets attributes read by Rebirths, AreaGateClient, StatUpgrades.

## Notes
- The full code lives in Roblox Studio (open the script there).
- Added 2026-12-06.
