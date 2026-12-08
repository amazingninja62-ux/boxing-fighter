---
tags: [boxing-sim, bugs]
updated: 2026-12-07
---
# Bugs
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · New bug? Copy [[_Templates/Bug Template|Bug Template]].

> Status: 🔴 open · 🟡 known/accepted · 🟢 fixed

## 🔴 Open
### B-IC1 — Smooth icons need the EditableImage setting
- **Where:** `PixelIcons` / `SmoothIcons`.
- **What happens:** with Game Settings → Security → Allow Mesh / Image APIs off, the output shows "EditableImage is not accessible" and the pixel icons are used instead.
- **Fix:** turn that setting on (it's needed in the published game too).

### B-PT1 — Playtime counts only while data is loaded
- **Where:** `DailyRewards` playtime loop.
- **What happens:** if a player's data fails to load (`DataLoaded` not set), their playtime doesn't count, so no gifts unlock that session. This is on purpose so progress isn't lost, but it may confuse players.
- **Fix idea:** show "Data didn't load, rejoin" on the Playtime tab.

### B1 — Second hatch can be "silent"
- **Where:** [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] — `EggHatching` (server) vs `EggHatchClient`
- **What happens:** the server cooldown (3.4 s for 1 egg) is shorter than the hatch animation (~3.7–4 s). Pressing OPEN again right at the end of an animation charges punches and gives pets, but the client skips the animation because one is still playing.
- **Fix idea:** queue the next animation on the client, or raise the server cooldown to ~4.2 s.

### B4 — Punch animation is R15-only
- **Where:** [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] — R6 avatars don't animate (gloves still show).

### B7 — Punches can be half numbers
- **Where:** [[Boxing Simulator/Systems/Punches (Currency)|Punches]] — the Turtle's x4.5 adds 4.5 per punch, so the total can end in .5.
- **What happens:** the counter rounds **down** (shows 13 when you have 13.5). Prices still work. Not really a bug, but players might notice the counter jump by 4 then 5.
- **Fix idea:** fine as is; or show one decimal, or make all multipliers whole numbers.

### B9 — Pets page shows pet types, not individual pets
- Duplicates share one card with a count ("x3"); equip/delete work one copy at a time from the detail view. Fine while pets have no levels; needs per-pet IDs if pets get levels/names.

### B14 — Test clicks by screen position can miss
- When Claude tests by clicking screen coordinates, the click can land in the world (a punch) instead of on a button. Clicking buttons by name works. Not a player-facing bug; real clicks on buttons work.

### B20 — Saving untested in Studio
- Studio has **API access off**, so DataStores are refused and saving is skipped (a yellow ⚠ message shows). Turn on Game Settings → Security → *Enable Studio Access to API Services*, or test in the published game.

## 🟡 Known / minor
### B17 — Fight balance is a first guess
- Enemy health grows ×2.6 per area (Area 10 grunt ≈ 815K, boss ≈ 8.1M) while player damage = 10 × punch power. Needs playtesting; tweak `AreaConfig.Stats` / `PlayerDamage`.

### B18 — Old blocky trees on the area cliffs were recoloured, not replaced
- The cliff trees from the grassland now take the area colours (e.g. cream "trees" on the beach). Could swap them for themed props later.

### B16 — Pets are MeshParts now
- Pet changes need Blender → FBX → Import 3D (uploads new meshes). Each import creates new mesh assets on the account. Keep `Game Assets/BoxingSimPets.blend` as the source.

### B15 — Rebirth icon is pixel-drawn
- The icon is ~180 small frames (48×48 grid), so edges look slightly blocky when zoomed in. For a perfectly smooth icon, upload a PNG (Studio → Asset Manager, or Creator Hub) and swap it into an `ImageLabel` — Claude can do the swap given the asset ID.

### B5 — Unused darker button edge
- `EggPanelClient` creates an inner `UIStroke` for the OPEN buttons but never parents it, so the darker inner edge doesn't show. Harmless.

### B6 — Leftover test objects
- `SizeReferenceDummy` and the empty `BoxingRings` folder are still in Workspace; invisible `Baseplate` still exists. Delete the dummy before release.

## 🟢 Fixed (history)
- B23 Speed stat reset walk speed to 16 (lost the 2x speed) → base is now StarterPlayer's 32 (12-07)
- B22 Thin cap "bars" on area cliffs looked like overlapping land → merged into the blocks below (12-06)
- B21 Gate walls flickered when moving (overlapped the cliff blocks) → rebuilt as non-overlapping cliff columns; gate bars removed (12-06)
- B19 Enemies could overlap → they now push apart (12-06)
- B12 Pet Dex reset on rejoin → saved with the player data (12-06)
- B2 No saving → DataStore saving via `PlayerData` (12-06)
- B13 Egg cut off on the hatch screen → camera distance now fits the whole model (12-04)
- B11 Egg panel showed behind the Pets page → egg panel hides while the Pets page is open (12-04)
- B10 Pet detail could open facing away → all pets now face the screen first, then spin together (12-04)
- B8 Pet boost was "best owned" → boosts now come from **equipped** pets and add together (12-04)
- B3 +1 popup glove could go missing → popup uses `PetSystem.GloveIcon` (12-04)
- Punch arms pointed wrong while running → arms now replace the run swing (12-02)
- Punch animation didn't move arms on new avatars (AnimationConstraint) → Transform-per-frame method (12-02)
- Pet pictures didn't show on floating signs (ViewportFrame in BillboardGui) → screen-space panel (12-03)
- Egg panel glove icons too small / missing → fixed (12-03)
- Area 1 Buy button not clickable → sign copied into PlayerGui (12-02)
