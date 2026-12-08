---
tags: [boxing-sim, script]
---
# AreaGateClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] |

## What it does
For each of the 10 gates: copies its sign into PlayerGui (so Buy is clickable), shows a grey "Beat <boss>!" button until the previous boss is beaten, asks the server to buy, fades the gate for this player once bought. Messages: "Need X more!", "Unlock Area N first!".

## Settings you can change
- Uses `AreaConfig.Areas` for boss names

## Talks to
`BuyArea` → [[Boxing Simulator/Scripts/AreaPurchases|AreaPurchases]]

## Notes
- The full code lives in Roblox Studio (open the script there).
-
