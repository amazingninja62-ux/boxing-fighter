---
tags: [boxing-sim, script]
---
# DevTools
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Dev Panel|Dev Panel]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Dev Panel|Dev Panel]] |

## What it does
Marks devs (`IsDev` attribute) and handles DEV-panel requests: add punches, **give a pet** (`DevGivePet`, name checked against `EggConfig.Pets`, amount 1–100) and **clear all pets**. Studio = always dev; live game = owner (or group owner) + `EXTRA_DEVS`.

## Settings you can change
- `EXTRA_DEVS = {}` — add tester UserIds
- Max ±1,000,000,000 per request; punches never go below 0

## Talks to
`DevAddPunches`, `DevGivePet` ← `DevPanel`

## Notes
- The full code lives in Roblox Studio (open the script there). 
- 
