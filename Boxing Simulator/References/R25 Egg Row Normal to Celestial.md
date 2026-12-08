---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R25 Egg Row Normal to Celestial
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R25 Egg Row Normal to Celestial.png]]

**Type:** image (in-game scene) · **Sent:** 2026-12-07 · **Request:** "add these ones aswell" (batch of 8, R25–R32)

## What's in it
Four eggs on low **ornate pedestals** (metal frame with corner spikes) in front of a brick-red stud wall with grass on top: **Normal Egg** (white, 🏆25), **Shock Egg** (purple with dark cracked plates, 🏆2,500), **Chaos Egg** (red with dark lava-crack plates, ⓡ99, "⚡SUPER OP⚡"), **Celestial Egg** (glowing gold with swirls, ⓡ199, rainbow "ULTRA OP"). Name in big outlined coloured text under each egg; price with icon above.

## How it would work in Roblox
- Each stand = pedestal model + egg model + `BillboardGui` (price above, name below).
- Egg textures: base sphere mesh + darker "plates" (Blender) or a `SurfaceAppearance`; glowing eggs use Neon parts + `PointLight` + particles.
- "SUPER OP" / "ULTRA OP" = extra `BillboardGui` label with a rainbow `UIGradient` for Robux eggs.

## Research
Couldn't identify the exact game from this screenshot.

## Takeaways for Boxing Simulator
- Our egg stands could get **names in big coloured text under the egg** (we still call them Egg 1–4 — real names needed).
- Cracked-plate eggs are a nice Blender idea for Egg 3/4 (e.g. a dark "Champion" egg with gold cracks).

## Related
- [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]
