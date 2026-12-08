---
tags: [boxing-sim, preferences]
updated: 2026-12-07
---
# Preferences & Lessons
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

Read this with 00 Start Here at the start of every new chat. It holds what James wants and what we learned the hard way, so nothing has to be re-explained.

## James's design preferences
- **Everything stud-themed.** Use Blender (MCP) for models: pets, eggs, gloves.
- **No visible walls or bars beside the gates.** Rejected: tall ridge walls, lintel "bars", 2.5-stud cap "bars", glass barriers. **Accepted:** spawn-style cliff walls (48 studs tall) at gates 2–10.
- **Land:** no overlapping pieces, colours match on both sides of an area, and the 2-shade checker pattern stays consistent across the whole map.
- **Area 1 is a road theme** (asphalt tops), with no yellow road lines.
- **Walk speed stays 2x** (`StarterPlayer.CharacterWalkSpeed = 32`). Anything that sets speed must build on it (see `StatsConfig.WalkSpeed`).
- **Rebirth symbol:** chunky clockwise arrows, red on top and white/blue on the bottom, like every reference.
- **UI style:** chunky white text with thick black outlines (FredokaOne), black-bordered panels, bright gradients, stud textures, red "!" badges on anything claimable.
- **Rewards page = the "Colorful Blank Reward Board" template:** blue stud header bar, grey board, square gradient cards (orange, cyan, blue / yellow, magenta, green) and a tall pink→orange→yellow→green Day 7 card.
- **Icons must be smooth, not pixelated.** Style per [[Boxing Simulator/References/R57 Icon Sheet Flat Shaded|R57]]–[[Boxing Simulator/References/R60 Icon Sheet Glossy Tiles|R60]]: thick dark outline, gradient fill, white gloss, soft shadow underneath.
- **References:** only add photos that are new (skip repeats). Each one gets R-number, image, and a note with what's in it, how it works in Roblox, research, takeaways and links.
- **Vault routine:** after each session, update 00 Start Here, Changelog and Bugs.

## Working with Studio (lessons)
- Edit only in **Edit mode**. If James is playtesting, ask him to stop, or stop it and tell him.
- Wrap edits in `ChangeHistoryService` TryBeginRecording / FinishRecording.
- Patch scripts with plain `string.find` and replace once. **Never** use `gsub` replacement strings that contain `%`.
- Use `[==[ ... ]==]` for long strings in execute_luau. Plain `[[ ]]` failed to parse when the code itself contained `]]`.
- When a module is required from the MCP, Studio can return an old cached copy. Require a fresh `:Clone()` to test.
- Screenshots come out black if Studio is minimized. Keep it maximized.
- Clicking around Studio with computer use is unreliable: clicks have landed in the viewport, and menus don't show in screenshots. Prefer scripts.
- **3D import that worked:** File menu → Import, type the path in File name, Enter, then Import in the preview. Blender exports use `axis_forward='-Z'`, `axis_up='Y'`, scale 1. Imported MeshParts arrive ×100 with X flipped, so scale ×0.01 around the base.
- Blender: after `open_mainfile`, run the building code in a **separate** call, or it errors.
- DataStores are off in Studio until **Game Settings → Security → Enable Studio Access to API Services** is on. Saving and leaderboards fall back gracefully meanwhile.

## Images and icons (lessons)
- Uploading images to Roblox from the assistant needs the folder approved in **Assistant Settings → MCP Permissions**. Without it uploads fail.
- Workaround in use: icons are packed as 80×80 images in `ReplicatedStorage.SmoothIcons` and rebuilt with EditableImage by `PixelIcons.Draw`. This needs **Game Settings → Security → Allow Mesh / Image APIs** on, or the old pixel icons show.
- Finished icon PNGs: `Game Assets\icons`.

## Map facts
- 8-stud grid: cliff columns and tile centres are ≡ 4 (mod 8).
- Spawn oval: centre (0, 34), semi-axes 100 × 72. Area n starts at z = 128 + (n−1)·88, each 88 long, corridor x ±48.
- Floor tiles: `workspace.GroundPattern` (8×0.2×8, Studs top). Bright `0.5686, 0.9216, 0.2353` / shamrock `0.4118, 0.8314, 0.1569`.

## Saving tokens (agreed tips)
- Bundle several changes into one message, and start a new chat for each new feature.
- Say "no playtest needed" for small tweaks.
- Send reference images in one batch.
