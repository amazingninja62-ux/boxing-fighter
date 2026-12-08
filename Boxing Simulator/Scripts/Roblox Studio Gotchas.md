---
tags: [boxing-sim, lessons]
---
# Roblox Studio Gotchas
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

Things we ran into while building — worth remembering.

- **Save often (Ctrl+S).** Big rebuilds get split into several undo steps, so **Ctrl+Z can leave the map half-undone** (this happened once — rings and walls vanished). A save is a safe point to go back to.
- **You can't edit during a playtest.** Scripts and parts can only be changed in Edit mode; stop the test first (Shift+F5). Changes made during a test are thrown away.
- **New avatar joints are `AnimationConstraint`, not `Motor6D`.** Their `C0` is read-only and moving the attachments did nothing. What works: set each joint's **`Transform` every frame in `RunService.PreSimulation`** (after the Animator).
- **Layer punches correctly:** adding a pose on top of the run animation makes punches point the wrong way while running — the arms need to *replace* the run swing during the punch.
- **ViewportFrames don't render in BillboardGuis** (floating signs). For 3D pet pictures, use a **ScreenGui** and position it over the object with `Camera:WorldToViewportPoint`, or use real 3D models.
- **Buttons on SurfaceGuis** (signs on parts) only work when the SurfaceGui is in **PlayerGui** with `Adornee` set to the part.
- **SurfaceGui sizing:** set `SizingMode = PixelsPerStud`, otherwise `PixelsPerStud` is ignored and text comes out tiny.
- **Neon** ignores lighting (good for a flat sky) but brightens colours a lot — pick a darker colour than you want.
- **Glass** material brightens what's behind it, so "dark glass" barely looks dark; SmoothPlastic + Transparency shows true colour.
- **Atmosphere** can't make a flat-colour sky — thick atmosphere just fogs the whole map.
- **Coplanar parts flicker (z-fighting)** — offset or merge them.
- **No SpawnLocation** → players spawn near (0,0,0).
