---
tags: [boxing-sim, areas]
---
# Areas & Gates
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ 10 areas + 10 gates working, sealed off and saved (2026-12-06).

## Layout
- The corridor south of the spawn bowl holds **10 areas in a row**, each **88 studs long** (11 floor tiles) and 96 wide. Area n starts at **z = 128 + (n−1) × 88**; Area 10 ends at z = 1008 against a themed end wall.
- Every area has its own **stud theme** (floor checker, cliff colours, props) — see the table in [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]].
- A **gate** stands at the start of each area: `Workspace.Area<N>Gate` (96 × 48 × 16, see-through dark grey) with attributes `Price` and `Area`.

## Sealing the areas
- **Now (11:10 pm):** no glass. Every gate has a **spawn-style cliff wall** on both sides: a 4-block-deep band of cliff raised to 48 (gate height) in the area's colours and themed top, part of `BoundaryWalls.Cliffs`. Plus `AreaGuard`.
- *(11 pm, replaced)* visible light-blue **glass barriers** (`GateBarriers`) on every gate line, beside and above the gate, 24 studs above the nearby cliffs; `AreaGuard` still runs.
- *(10:45 pm, replaced)* no visible walls by the gates (the user doesn't want them). `Workspace.GateBlockers` = invisible collidable panels on every gate line, beside and above the gate, up to y 260, plus `AreaGuard`.
- `Workspace.GateRidges`: at every gate line a **studded land ridge** runs from the gate edge (x ±48) out past the cliffs (x ±144), built as **8-stud cliff columns** stacked on top of the existing cliff columns (no overlap, so no flicker) up to 16 studs above the tallest nearby cliff, with cliff-style checker colours and a grass cap. No bar over the gate.
- `AreaGuard` (server): every 0.5 s, anyone standing past the gate of an area they haven't bought is moved back in front of that gate. So even glitching over the wall doesn't work.

## Gate signs
- "**Area N: Name**", glove icon + price, green **Buy** button (same style as the original Area 1 gate, from [[Boxing Simulator/References/R04 Area Gate Sign|R04]]).
- Area N ≥ 2 shows a grey **"Beat <previous boss>!"** button until you've beaten the boss of Area N−1.

## Buying (rules)
1. **Area 1:** 250 punches.
2. **Area N ≥ 2:** previous area unlocked **and** previous area's boss beaten (`BossesBeaten ≥ N−1`) **and** the punch price.
3. On success the server sets `Area<N>Unlocked = true`; the gate fades and becomes walk-through **for that player only**.
- Messages: "Need X more!", "Unlock Area N−1 first!".

| Area | Price |
|---|---|
| 1 Street Gym | 250 |
| 2 Sunny Beach | 1,500 |
| 3 Dusty Desert | 6,000 |
| 4 Wild Jungle | 25,000 |
| 5 Frosty Peaks | 100,000 |
| 6 Haunted Hollow | 400,000 |
| 7 Candy Land | 1,500,000 |
| 8 Volcano Core | 5,000,000 |
| 9 Cyber City | 15,000,000 |
| 10 Galaxy Arena | 50,000,000 |

Change prices in `AreaConfig.Areas[n].Price` **and** each gate's `Price` attribute + sign text (`GateSign > Panel > Cost > Price`).

## Scripts involved
| Script | Where | Job |
|---|---|---|
| `BuyArea` | ReplicatedStorage (RemoteFunction) | Client asks to buy an area |
| [[Boxing Simulator/Scripts/AreaPurchases|AreaPurchases]] | ServerScriptService | Checks previous area, boss, price; subtracts; sets unlocked |
| [[Boxing Simulator/Scripts/AreaGateClient|AreaGateClient]] | StarterPlayerScripts | Clickable signs for all gates, boss lock text, opens bought gates (also when a save loads) |
| [[Boxing Simulator/Scripts/AreaGuard|AreaGuard]] | ServerScriptService | Keeps players out of unbought areas |

## Related references
- [[Boxing Simulator/References/R04 Area Gate Sign|R04 area gate sign]]
- [[Boxing Simulator/References/R06 Oval Spawn Bowl|R06 oval spawn (gate in the neck)]]

## Bugs
See [[Boxing Simulator/Bugs|Bugs]].

## My notes
- 
