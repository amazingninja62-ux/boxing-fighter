---
tags: [boxing-sim, reference]
added: 2026-12-04
---
# R10 Rebirth Button
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R10 Rebirth Button.png]]

**Type:** image (cropped HUD button) · **Sent:** 2026-12-04 · **Request:** "make the rebirth similar to this"

## What's in it
A single square HUD button from a Roblox simulator:
- **Hot pink / magenta tile** with rounded corners, a thick dark outline and a soft top-to-bottom gradient.
- **Icon:** a "refresh / cycle" symbol — two chunky curved arrows chasing each other in a circle. The **top arrow is red**, the **bottom arrow is white with light-blue shading**, both with thick dark outlines, and the circle is tilted slightly.
- **"Rebirth"** in white rounded bold text with a black outline along the bottom.
- **"96%"** in white outlined text, tilted, hanging off the **top-right corner** — progress toward the next rebirth.

## How it would work in Roblox
- **Tile:** `TextButton` with `UICorner`, a border `UIStroke` and a vertical `UIGradient` (light pink → deep magenta).
- **Arrows without image assets:** each arc is a round `Frame` (UICorner radius 1) whose `UIStroke` draws a ring; a `UIGradient` *on the stroke* with a hard transparency cut hides half the ring. Stack a thicker dark ring under a thinner coloured one for the cartoon outline. Arrowheads = a small square `Frame` with a 45° gradient cut (half of a square along its diagonal = a triangle), again dark-under-colour.
- (Alternative: upload a PNG icon as a Decal and use an `ImageLabel` — sharper, but needs an asset.)
- **Percent:** `TextLabel` anchored past the top-right corner, `Rotation ≈ 8°`, text = `floor(punches / nextCost × 100)%`, clamped to 100. Recolour/pulse when it hits 100% to say "ready".
- **Font:** FredokaOne with a thick black `UIStroke` matches.

## Research
- Couldn't identify the exact game from this crop. The look (stud-style, bright tile, outlined icon, % progress on the rebirth button) is the standard modern Roblox simulator HUD style sold in many UI kits, e.g. simulator UI packs on BuiltByBit that bundle Rebirth menus, progression bars and HUD buttons — [Roblox Simulator GUI Pack](https://builtbybit.com/resources/roblox-simulator-gui-pack.105322/), [Modern Cartoon Simulator UI](https://builtbybit.com/resources/modern-cartoon-simulator-ui.109159/).
- Common pattern in rebirth simulators: the rebirth button only becomes usable once you reach the requirement, so showing progress on the button tells players how close they are.

## Takeaways for Boxing Simulator
- ✅ Done 2026-12-04: Rebirth button rebuilt in this style — pink gradient tile, red/white circular-arrows icon drawn with frames (no image upload needed), "Rebirth" label, tilted **%** in the top-right that turns **green and pulses at 100%**. Rebirth panel's progress bar changed to pink to match.
- ✅ v2 (4:20 pm): redrawn as our own SVG/PNG with **clockwise** arrows, 3D squash and flat facet shading, drawn in-game from 64×64 colour runs. Tile gradient more vibrant (hot pink → violet).
- Reuse the same "ring + gradient mask" trick for other icons (e.g. a settings gear, timers) so the HUD stays consistent without uploading images.
- Consider giving the Pets button the same tilted corner counter style (e.g. pet count).

## Related
- [[Boxing Simulator/Systems/Rebirths|Rebirths]] · [[Boxing Simulator/Systems/Style Guide|Style Guide]] · [[Boxing Simulator/Scripts/RebirthClient|RebirthClient]]
