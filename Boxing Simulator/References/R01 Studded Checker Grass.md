---
tags: [reference, map, style]
type: image
source: sent in chat
date-added: 2026-12-02
---
# R01 Studded Checker Grass
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

![[R01 Studded Checker Grass.png]]

## What's in it
A close-up of ground made of square tiles in **two bright lime greens** laid out as a **checkerboard**, with **LEGO-style studs** on every tile.

## Breakdown — how it would work in Roblox
- **Layout:** a grid of flat Parts (one per square), alternating two colours by `(x + z) % 2`.
- **Style:** `Material = Plastic` + `TopSurface = Studs` gives the classic stud look. Bright, saturated greens.
- **Scripting ideas:** generate tiles with a loop; yield (`task.wait()`) every few rows so Studio doesn't freeze; mark them `Locked`.
- **Performance:** one part per tile adds up — smaller tiles = 4× the parts. Only tile the playable area.

## Research
- Source game not identified (a cropped ground texture). The studded-plastic look is Roblox's classic surface style.

## Takeaways for Boxing Simulator
- Studded checker floor = instant "simulator" look; keep it bright and level (tiles flush, no lips).
- Tile size matters: 8-stud squares match the cliff blocks.

## What we built from it
Studded checker floor (first 16-stud, now 8-stud squares, light `145,235,60` / dark `105,212,40`) → [[Boxing Simulator/Systems/Map & World|Map & World]]

## Related systems
- [[Boxing Simulator/Systems/Map & World|Map & World]] · [[Boxing Simulator/Systems/Style Guide|Style Guide]]
