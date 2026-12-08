---
tags: [boxing-sim, script]
---
# PunchRelay
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]] |

## What it does
Sets `Punches = 0` on join. On each punch from a client: checks combo index 1–3, rate-limit, alive; adds **`RebirthConfig.PunchGain(player)`** punches = PunchMultiplier × RebirthMultiplier (the attribute is set by [[Boxing Simulator/Scripts/PetInventory|PetInventory]] from equipped pets; PunchRelay only sets it to 1 on join); relays the punch to every other player so they see the animation.

## Settings you can change
- `MIN_GAP = 0.15` s — minimum time between counted punches

## Talks to
Also fires `ServerStorage.PlayerPunched` on every counted punch so [[Boxing Simulator/Scripts/EnemyManager|EnemyManager]] can check for enemy hits.

`PunchRemote` ← `PunchInput`; → other clients' `PunchInput`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
