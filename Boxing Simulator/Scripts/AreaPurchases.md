---
tags: [boxing-sim, script]
---
# AreaPurchases
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | Script (server) |
| Location in Studio | `ServerScriptService` |
| System | [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] |

## What it does
Handles buying any `Area<N>` (1–10). Checks: previous area unlocked (N ≥ 2), previous boss beaten (`BossesBeaten ≥ N−1`), enough punches for the gate's `Price`. Subtracts and sets `Area<N>Unlocked = true`. Returns `(true, 0)` or `(false, needed | "boss" | "previous" | "invalid")`.

## Settings you can change
- Gate part `Area<N>Gate` with `Price` attribute

## Talks to
`BuyArea` (RemoteFunction) ← [[Boxing Simulator/Scripts/AreaGateClient|AreaGateClient]]

## Notes
- The full code lives in Roblox Studio (open the script there).
-
