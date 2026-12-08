---
tags: [boxing-sim, changelog]
updated: 2026-12-06
---
# Changelog
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

> Newest first. One section per session.

## 2026-12-07 (9:20 pm EST) — Figma UI design
- Built the user's mockup (Colorful Game Rewards UI Showcase) in Figma: Daily Rewards, Playtime Rewards and Stats + side buttons, using 19 reusable icon components. File: https://www.figma.com/design/P6dLPhWF4lnoaN5w2mj6rX
- Not in the game yet. Next step: rebuild the Studio UI to match it.

## 2026-12-07 (7:00 pm EST) — Reward board template + smooth icons
- Rewards page rebuilt to match the user's "Colorful Blank Reward Board" template: black frame, blue square-stud header bar, grey board, square-cornered gradient cards (orange / cyan / blue / yellow / magenta / green, then a tall pink→orange→yellow→green Day 7), square stud texture. The Playtime tab uses the same board with 5×2 cards. Old copy: ServerStorage.DailyRewardsClient_v2.
- Smooth icons: `ReplicatedStorage.SmoothIcons` holds the 11 new icons as 80×80 packed images. `PixelIcons.Draw` rebuilds them as EditableImages, which affects Rewards, Stats and the Gems counter.
- **Needs:** Game Settings → Security → **Allow Mesh / Image APIs** turned on. Until it is, the old pixel icons are shown automatically.

## 2026-12-07 (6:40 pm EST) — Smooth icons (waiting on upload)
- Redrew 11 icons as smooth 256px PNGs in the style of R57–R60 (thick outline, gradient, gloss, drop shadow). They're in `Game Assets/icons`.
- `PixelIcons.Draw` now uses an ImageLabel whenever `PixelIcons.Images[name]` has an asset id, and falls back to the pixel drawing otherwise.
- **Blocked:** uploading needs `Game Assets\icons` approved in Studio → Assistant Settings → MCP Permissions.
- Filed icon style references R57–R60.

## 2026-12-07 (later) — References R42–R56
- Filed 15 store/HUD/fuse/boss references (R42, R43, R44, R45, R46, R47, R48, R49, R50, R51, R52, R53, R54, R55, R56) with notes. No game changes.

## 2026-12-07 (7:30 pm) — Rewards redesign, playtime gifts, new icons
- **Rewards page** (`DailyRewardsClient` rewritten; old copy in ServerStorage.DailyRewardsClient_v1): Daily | Playtime tabs, stud cards with spinning sunburst + pixel icons, red LOCKED / green CLAIM! / timer footers, rainbow Day 7 with "OP!" sticker. HUD button is now a gift ("Rewards") that wiggles when something is ready.
- **Playtime rewards:** 10 gifts at 1/3/5/8/12/18/25/35/45/60 min of play today (punches, gems, 2x potions, 60-min bundle). CLAIM ALL button, RESETS IN timer (UTC midnight). Server: `PlaytimeClaim` RF in `DailyRewards`; attributes `PlayDay`, `PlaySeconds`, `PlayClaimed` (saved).
- **Notifications:** red badge with count on the Rewards button and on each tab; "PLAYTIME GIFT READY!" banner when a new gift unlocks.
- **Icons:** new `ReplicatedStorage.PixelIcons` (Gem, Heart, Muscle, Bolt, Glove, GemFind, Potion, Gift, Clock, Star). Stats rows use drawn icons that bob; faceted gem icon on the Gems counter and Stats costs.
- References R33–R41 filed (5 repeats of R20–R24 skipped).
- Tested: playtime claim-all paid 3 gifts (+250 punches), badge count updated, no script errors.

## 2026-12-07 (6:30 pm) — Blender shop gloves, glove + egg effects
- **New shop glove model (Blender):** proper boxing mitt — rounded fist with knuckle bulge, wrapped thumb, cuff with two trim bands, laces on the back, shine highlight (`Game Assets/ShopGlove.fbx`, blend text `glove1`). Stored as `ReplicatedStorage.GloveModel`; all 10 shop displays use it, painted per glove (`GloveConfig.Paint` now also colours Trim / Laces / Shine)
- **Top 4 glove effects** (`GloveConfig.Effects`, on the shop displays *and* on your hands when equipped): Lava = flames + embers + orange light; Golden = gold sparkles + light; Galaxy = star sparkles + purple mist + light; Champion = rainbow sparkles + light and the glove **cycles through the rainbow** (CollectionService tag `RainbowGlove`, animated in `GloveShopClient`)
- **Top 4 glove animations:** they float higher, spin all the way round, tilt and pulse in size (the other 6 sway as before)
- **Frostbite Egg:** falling snow, icy sparkles, cyan light (plus its orbiting ice shards)
- **Mystic Egg:** rising magic sparkles, purple mist, magenta light and **6 orbiting stars with trails**
- Both eggs' glowing parts and lights now **pulse** (`EggStandFX`)

## 2026-12-07 (5:45 pm) — Bigger spawn oval, real sky, glove stage, rebirth icon
- **Sky:** the blue box around the map (`Workspace.SkyBox`) is now invisible (still blocks players), so the real sky shows: sun on, **Terrain clouds** (cover 0.58), soft Atmosphere haze, softer sun rays
- **Spawn oval bigger:** new oval centred (0, 34), 200 × 144 studs (was about 152 × 104). Cliffs inside it removed and floored (`GroundPattern.SpawnExpansion`); a fresh terrace ring around it (16 → 32 → 48 high going outwards, grass caps, two-tone dirt); hollow cliff columns filled to the ground; buried/floating decorations removed. The separate leaderboard corner is gone (filled back in)
- **Leaderboards** moved inside the oval on the west side, facing the middle (Punches, Gems, Robux Spent, Rebirths, left to right)
- **Glove Shop stage:** one stepped stud stage on the east side — front row of 5 (Classic → Sunset) on the low tier, back row of 5 (Frost → Champion) on the high tier with a step, gold edge strips, back wall and the GLOVE SHOP sign
- **Rebirth symbol** now matches the reference images: chunky clockwise **red (top) and white/blue (bottom)** arrows with a thick outline and shading (64×64 colour runs); gently wobbles, more when a rebirth is ready
- Fixed: new floor tiles were first placed 4 studs off the grid (holes/overlaps) — rebuilt on the 8-stud grid

## 2026-12-07 (5:25 pm) — 2x run speed restored
- Bug: the Speed stat set walk speed to 16 + bonus, undoing the game's 2x speed (32). `StatsConfig.WalkSpeed` now uses `StarterPlayer.CharacterWalkSpeed` (32) + the Speed bonus, so Speed Lv 10 = 52

## 2026-12-07 (evening) — Egg names, mystery pets, glove shop, daily rewards, leaderboards, new rebirth page
- **Egg names:** Basic Egg (unchanged look), **Frostbite Egg**, **Mystic Egg**, **Champion Egg** — on the stand signs, egg panel, hatch screen and Pet Dex
- **New egg models (Blender):** Frostbite = glassy ice egg with a snow cap, ice crystals and glowing dots; Mystic = dark purple with glowing magenta cracks, gem and stars; Champion = gold with a red championship belt + plate, crown and stud rows. Used on the stands and in the hatch animation (old eggs kept in `ServerStorage.OldEggs`). Files: `Game Assets/BoxingSimMystery.fbx`, `mystery_colors.json`, blend text `pets5`
- **Mystery pets (Blender), one per egg, 0.5% each shown as "???":** Boxer Bunny x15 (Basic), Frost Wolf x60 (Frostbite), Void Dragon x150 flying (Mystic), Golden Griffin x500 flying (Champion). New rarity **Mystery** (pink). Common pet chance −0.5% to make room. Egg panel now 3 columns; Pet Dex cards scaled to fit 5 per egg
- **Rebirth page + symbol redone:** new symbol = two white chasing arrows (56×56 runs) that slowly spin (fast when ready); page with pink→purple stud header, **Before → After** boxes (rebirth count + punch boost, rainbow new value), "Resets your Punches — keeps pets, gems, areas & stats!", stud progress bar with glove, big REBIRTH button. Old script kept in `ServerStorage.RebirthClient_v1`
- **Glove Shop** (east side of spawn): 10 gloves on pedestals — Classic (free) x1, Sky 500 x1.25/+10% dmg, Lime 2.5K x1.5/+20%, Royal 10K x2/+35%, Sunset 40K x3/+50%, Frost 150K x4.5/+75%, Lava 500K x6.5/+100%, Golden 2M x10/+150%, Galaxy 8M x15/+225%, Champion 30M x25/+350%. Walk up + press **E** to Buy/Equip; pads red/green/gold; arrow over the next glove; your gloves change colour. Saved
- **Daily Rewards** (calendar button, **J**, opens itself when a reward is waiting): Day 1 +500 Punches, Day 2 +25 Gems, Day 3 +2,500 Punches, Day 4 2x Punches 15 min, Day 5 +75 Gems, Day 6 2x Gems 30 min, **Day 7 MEGA: Boxer Bunny + 300 Gems + 25K Punches + 2x Punches 30 min**. Miss a day → back to Day 1. Saved
- **Bigger spawn + Leaderboard corner:** north-west corner of the spawn dug out (72×64 studs of new floor, walls rebuilt to 48), 4 stud-framed boards — **Most Punches, Most Gems, Robux Spent, Most Rebirths** — with the #1 player's avatar on top. Global via OrderedDataStores (falls back to players in the server when DataStores are off)
- **Robux tracking:** new `Purchases` script (ProcessReceipt + game pass prompts) adds to a saved `RobuxSpent`
- Left buttons now: Pets, Rebirth, Stats, Daily (moved up to fit)
- Tested: egg panel 5 pets with ???, Frostbite hatch shows the new egg, Golden Griffin rolled 0.47% over 20,000 rolls, glove buy/equip (x1 → x1.5, gloves turn green), Day 7 claim (+300 gems, Boxer Bunny, 30 min boost), leaderboards filled + avatar, no script errors

## 2026-12-07 (later) — References R25–R32
- Saved 8 more reference screenshots as R25–R32 (.png + note each), linked from 00 Start Here. No game changes

## 2026-12-07 — References R11–R24
- Saved 14 reference screenshots into `References/` as R11–R24 (.png + note each) and linked them from 00 Start Here
- No game changes

## 2026-12-06 (11:25 pm) — Road dashes removed
- Removed the yellow road dashes (`RoadLines`) from Area 1

## 2026-12-06 (11:20 pm) — Road theme, matching sides, checker everywhere
- **Area 1 tops are now road:** dark asphalt two-tone checker with yellow road dashes (`Workspace.RoadLines`) on the hilltops; brick-red checker sides stay
- **Both sides of every area match:** each area has one dirt pair (main colour + 12% darker) and one top pair, used on the left and the right
- **Checker pattern everywhere:** all 5,868 dirt blocks and 1,980 tops past the spawn recoloured with the same 3D checker rule (`(x + y + z) % 2` on the 8-stud grid; tops `(x + z) % 2`), so the pattern no longer stops where the new gate walls meet the old cliffs

## 2026-12-06 (11:10 pm) — Cliff walls at every gate (like the spawn)
- Removed the glass barriers
- Gates 2–10 now have the same kind of wall as the Area 1 gate at spawn: a 4-block-deep band of cliff (z0−24 → z0+8, x ±48 → ±128) raised to **48** (gate height) wherever it was lower, in the area's own 2-shade checker with its themed top. Built in `BoundaryWalls.Cliffs` on top of the existing columns (old caps removed first, so no overlaps). 467 columns raised; 17 trees/decorations inside the band removed
- `AreaGuard` still keeps players out of unbought areas

## 2026-12-06 (11 pm) — Glass barriers + hilltop decorations
- **Glass barriers** (`Workspace.GateBarriers`) replace the invisible blockers: light-blue see-through glass panels on every gate line, beside the gate (x ±48 → ±132) and above it, 24 studs higher than the nearby cliffs. Solid, so nobody can walk past a gate. No glowing edge (looked like a bar)
- **Hilltop decorations** (`Workspace.HilltopDecor/Area1–10`): 16 stud-style props per area on the cliff tops (160 total), 4 kinds per theme — Street: cones, street lamps, bins, barbell racks · Beach: umbrellas, beach balls, shells, beach chairs · Desert: cacti, skulls, rocks, mini pyramids · Jungle: bushes, mushrooms, flowers, bananas · Snow: snowmen, snowy pines, ice crystals, snow piles · Haunted: tombstones, pumpkins, dead trees, ghost lanterns · Candy: lollipops, candy canes, cupcakes, gumballs · Volcano: lava rocks, fire crystals, lava pools, torches · Cyber: antennas, server towers, neon billboards, neon cubes · Galaxy: crystals, mini planets, stars, teleporter pads

## 2026-12-06 (10:50 pm) — Area 1 cliffs restyled
- Area 1 cliffs changed from flat dark red to a lighter brick-red **checker** (two shades, like the spawn's dirt checker)
- Added green grass tops to the 36 Area 1 columns that were missing them (by the Area 2 gate)

## 2026-12-06 (10:45 pm) — Gate walls removed for good
- Removed the gate walls again (I had misread "revert" — the user doesn't want them). Themed tops on the area land stay
- Back to invisible `GateBlockers` on each gate line + `AreaGuard`

## 2026-12-06 (10:40 pm) — Gate walls back + themed tops everywhere
- Put the gate walls back (cliff-style 8-stud columns on top of the cliffs, no bar over the gates); invisible blockers removed again
- **Themed top on every land column** in all 10 areas and on the gate walls (top block shortened by 2.5, cap added, so nothing overlaps): 1 grass · 2 beach grass · 3 pale sand · 4 jungle grass · 5 snow · 6 purple moss · 7 white frosting · 8 glowing lava · 9 neon cyan · 10 glowing cosmic violet. Gate walls use the theme of the land in front of them (gate 1 = spawn grass). 2,094 caps

## 2026-12-06 (10:30 pm) — Gate walls removed, grass on Area 1
- Removed the tall block walls (`GateRidges`) beside every gate
- Areas are still sealed: new `Workspace.GateBlockers` — invisible, collidable panels on each gate line beside the gate and above it (up to y 260), plus the `AreaGuard` server check
- **Grass on the Area 1 cliffs:** every terrace column in Area 1 got a green studded grass top (top block shortened by 2.5 so nothing overlaps) — 200 caps

## 2026-12-06 (10:20 pm) — No more bars on the area cliffs
- Removed the thin 2.5-stud top caps (the grey/coloured "bars" on every terrace) from all area cliffs past z 128: each was merged into the block under it (2,378 caps), so every column is one clean studded block
- Gate walls recoloured with one 2-colour checker per gate side, taken from the land you're standing on in front of that gate; gate-wall caps inside the areas merged the same way (gate 1 keeps its green grass top to match the spawn cliffs)
- Checked: no land pieces overlap (only small decorations like flowers/rocks touch)

## 2026-12-06 (10 pm) — Gate walls fixed
- Removed the bars (lintels) over every gate
- Gate walls were big slabs placed in the same space as the cliff blocks, so the two flickered (z-fighting) as the camera moved. Rebuilt `GateRidges` as **8-stud cliff columns** that start exactly on top of each existing cliff column, in the cliff's own checker colours, with a dirt + grass cap like the cliffs. Each side is one height: 16 above the tallest cliff near that gate (min 64)
- Removed 48 tree parts that stood on the gate lines

## 2026-12-06 (late night) — Stats page, saving, sealed areas, button polish
- **Stats page** ([[Boxing Simulator/Systems/Stats|Stats]]): new `StatsConfig`, `StatUpgrades` (server, `UpgradeStat` RemoteFunction) and `StatsClient` (blue dumbbell button under Rebirth, **T** toggles). 5 stats bought with Gems, cost = base × growth^level: Strength +10% damage, Health +25 HP, Speed +2 walk speed (max 10), Punch Power +10% punches, Gem Finder +10% gems. Green "!" on the button when something is affordable
- Hooked in: `AreaConfig.PlayerDamage` (× Strength), `PlayerMaxHealth(bosses, extra)`, `RebirthConfig.PunchGain` (× Punch Power), EnemyManager gem rewards (× Gem Finder), walk speed 16 + Speed bonus
- **Saving** ([[Boxing Simulator/Systems/Saving|Saving]]): `PlayerData` script, DataStore `BoxingSim_PlayerData_v1`, key `Player_<UserId>`. Saves Punches, Gems, Rebirths, BossesBeaten, Area unlocks, stat levels, pet counts, equipped pets, Pet Dex. Autosave 60 s + PlayerRemoving + BindToClose; 3 retries; a failed load blocks saving for that session. `RestorePets` BindableEvent puts equipped pets + Dex back in `PetInventory`; `Rebirths` follows the loaded attribute; `AreaGateClient` opens gates when an unlock arrives later. A yellow ⚠ message shows if saving is off
- **Areas sealed:** `Workspace.GateRidges` — 210 studded 8-stud slabs: a ridge each side of every gate from x ±48 to ±144, stacked to y 72 (above the cliff tops), plus a lintel over each gate; coloured in the theme of the area you're standing in. New `AreaGuard` server script moves anyone standing past a gate they haven't bought back in front of it (checked every 0.5 s)
- **Buttons:** Rebirth icon simplified to a single white circular arrow with a dark outline (48×48 runs); new `StudBackground` module adds a faint 4×4 stud grid behind the Pets, Rebirth and Stats buttons (and the stat icon tiles). Button column moved up so all three fit
- **Polish:** cliff trees recoloured per area (palms, snowy, purple haunted, pink candy, glowing lava/cyber/galaxy leaves); `AreaBanner` shows "AREA N / Name" when you enter an area; enemies push apart so they don't stack (B19); `Lighting.GameColor` colour correction (+saturation/contrast)
- Tested: Stats page opens, upgrade spends gems (500 → 480, Punch Power Lv 1); Speed Lv 2 → walk speed 20; Health Lv 2 → 150 HP; guard pushed a player out of an unbought area; banner "AREA 1 Street Gym"; no console errors. DataStore refused in Studio (API access off) — handled with a warning

## 2026-12-06 (night) — 10 fighting areas, combat, Gems
- **20 Blender enemies** (`Game Assets/BoxingSimEnemies.blend/.fbx`, `enemy_colors.json`): Street Thug / Big Tony, Crab Brawler / Shark Champ, Scorpion / Pharaoh Mummy, Monkey / Croc King, Snowman / Yeti, Skeleton / Ghost King, Gummy Bear / Cake Golem, Lava Blob / Magma Golem, Boxing Bot / Mecha Boxer, Alien / Galaxy Emperor. Arms (`L_`/`R_`) and legs (`LL_`/`RL_`) separate for animation. Imported with Import 3D → `ReplicatedStorage.Enemies`
- **10 areas** (88 studs each, z 128–1008): floor tiles and cliffs recoloured per theme (all still studded), old grass decorations removed, stud-block props per theme, raised **boss stage** with gold-topped corner posts, end wall after Area 10
- **Gates 2–10** cloned from the Area 1 gate: "Area N: Name", price, grey "Beat <boss>!" until the previous boss is beaten. `AreaPurchases` + `AreaGateClient` rewritten for any area
- **Combat:** new `AreaConfig`, `EnemyManager` (server AI, hits, rewards, respawns), `EnemyClient` (models + animations + health bars + hit FX), `CombatHUD` (Gems counter, health bar, hurt flash/shake, popups, boss banner). `PunchRelay` fires `ServerStorage.PlayerPunched`
- **Gems** currency (player attribute + leaderstat), no use yet. `BossesBeaten` attribute; max health 100 + 50 per boss
- Tuned after testing: punch reach 4.5 → 6.5, knockback 1.4 → 0.6, popups moved left of the panels
- Tested: Area 1 thugs chase + punch (player 100 → 82); thug kill → +2 gems; Big Tony kill → banner, BossesBeaten 1, max HP 150, gate 2 shows Buy; Area 3 refused ("boss"), Area 2 bought; Areas 2, 6, 10 enemies spawn/chase; no console errors

## 2026-12-06 — Blender pets + Eggs 3 and 4
- Built all 16 pets in **Blender** (rounded chibi style, big glossy eyes, blush): refined the 8 existing pets and made 8 new ones. Decimated to ≈72k triangles total. Files in `Game Assets/` (`BoxingSimPets.blend`, `.fbx`, `pet_colors.json`, previews)
- Imported the FBX with Studio's **Import 3D** (141 MeshParts), regrouped into pet models with an invisible `Root` (bottom at y=0, facing −Z), coloured by part role, glowing parts set to Neon, wing parts renamed `Wing` so they flap. Old blocky pets moved to `ServerStorage.OldBlockyPets`
- **Egg 3 (Mystic, 25,000):** Bat 45% x15 (flies), Owl 35% x20, Unicorn 17% x30, Kitsune 3% x60
- **Egg 4 (Champion, 250,000):** Kangaroo 45% x45, Gorilla 35% x60, Lion 17% x90, Phoenix 3% x180 (flies)
- Stands 3 and 4 unlocked (`Egg` = Mystic / Champion), signs show 25,000 / 250,000 and EGG 3 / EGG 4; hatch eggs renamed `Mystic` / `Champion`; `EggOrder` includes all 4 (Pet Dex + DEV panel pick them up automatically)
- Tested: odds over 10,000 rolls each; 3× Egg 4 hatch (Gorilla, Kangaroo ×2, −750,000); Bat + Phoenix fly with 2 flapping wings; Phoenix+Bat+Kangaroo = x240; Pet Dex "Collected 5 / 16"; no console errors

## 2026-12-04 (4:20 pm) — Rebirth icon v2 + brighter buttons
- New Rebirth icon closer to [[Boxing Simulator/References/R10 Rebirth Button|R10]]: **clockwise** chunky red (top) and white (bottom) arrows, slightly squashed for a 3D look, flat two-tone shading (bright/dark red + pink highlight; white + cyan), thick dark outline
- Drawn as our own SVG → PNG (`Game Assets/RebirthIcon.png`), then built in-game as 64×64 colour runs (~300 frames) because uploading images from Studio needs a web URL
- **More vibrant buttons:** Rebirth tile hot pink → violet gradient; Pets tile yellow → orange gradient (no grey tint any more)

## 2026-12-04 (4:10 pm) — Rebirth button restyle (R10)
- Saved reference [[Boxing Simulator/References/R10 Rebirth Button|R10 Rebirth Button]] (+ note)
- Rebirth button now matches it: pink → magenta gradient tile, **red/white circular-arrows icon** with dark outlines (drawn with ring frames + gradient masks, no image upload), "Rebirth" label
- Spinning star and green "!" removed; a tilted **progress %** sits on the top-right corner (e.g. 96%), turns **green and pulses** at 100%
- Rebirth panel progress bar is pink (green when ready)
- Checked on screen at 9,600 / 10,000 → "96%"

## 2026-12-04 (4 pm) — Rebirths
- New [[Boxing Simulator/Systems/Rebirths|Rebirth system]]: cost `10,000 × (rebirths+1)²` (10k, 40k, 90k…), each rebirth **+50% punches** forever; resets punches only (keeps pets, Pet Dex, areas)
- Punches per click = equipped pets' boost × rebirth boost (`RebirthConfig.PunchGain`), used by `PunchRelay` and the +N popup
- New: `RebirthConfig` (ModuleScript), `Rebirths` (server), `RebirthRequest` (RemoteFunction), `RebirthClient` (UI)
- UI: purple **Rebirth** button with spinning gold star under Pets (green "!" when affordable, **B** key); panel with boost now → next, cost, progress bar, REBIRTH (click twice); celebration with gold flash, REBIRTH! text and confetti
- **Leaderboard** (`leaderstats`): Punches and Rebirths
- Egg menu also hides while the Rebirth panel is open
- Tested: 6,500 → panel showed 6,500 / 10,000 (grey button); 11,500 → rebirth → punches 0, Rebirths 1, next cost 40,000; 4 punches = 6 (x1.5); leaderstats Rebirths = 1; no console errors

## 2026-12-04 (3:50 pm) — Hatch screen shows the whole egg
- Fixed: when opening eggs the egg was cut off at the edges (camera too close after the hatch screen was made bigger)
- `EggHatchClient.setupViewport` now works out the camera distance from the model's size and the camera's field of view, so the whole egg (and pet) always fits — egg fit 1.08 (room to wobble), pet fit 0.9
- Tested: 3× Egg 2 — eggs fully visible while wobbling; Polar Bear / Penguin / Seal fully visible on reveal

## 2026-12-04 (3:45 pm) — Flying Ice Dragon, white costs, Egg 2 = 2,500
- **Ice Dragon flies** when equipped: hovers ~4.5 studs above the ground with a gentle bob and roll, leans forward when moving, and **flaps its wings** (faster while moving). Driven by `Flying = true` in `EggConfig.Pets` → any future pet can fly too
- Egg cost numbers are now **white** instead of yellow (egg signs + OPEN 1 / OPEN 3 buttons; button costs now have commas)
- **Egg 2 costs 2,500** punches (7,500 for 3)
- Tested: dragon at y≈6.5 vs Dog at 1.7; wings measured flapping up/down; signs show "25" and "2,500" in white

## 2026-12-04 (3:40 pm) — Dev panel pet picker
- [[Boxing Simulator/Systems/Dev Panel|Dev Panel]] got a **Give Pets** section: choose x1 / x5 / x10, then click any of the 8 pets (3D icon, name, boost, rarity border) to give it to yourself
- **Remove All My Pets** button (click twice to confirm)
- New RemoteEvent `DevGivePet`; `DevTools` checks dev status, pet name and amount (1–100) on the server
- Given pets auto-equip and unlock in the Pet Dex like hatched ones
- Tested: gave an Ice Dragon → auto-equipped, followed the player, punches gave +25

## 2026-12-04 (3:30 pm) — Pedestals, icy Egg 2, 4 new pets, Pet Dex
- **Pedestals** (`Incubators/IncubatorN/Pedestal`): round tiered pedestal under every egg (foot + trim, step with studs, column with neon band, top with trim + neon glow + PointLight). Eggs float above (bottom at y 5.2); signs raised
- **Cooler blue egg**: Glass ice shell (see-through) + Neon glowing **Core** + light; ice-crystal spikes around the pedestal; 6 **orbiting ice shards** (`Orbit` model, animated by `EggStandFX`); snow + sparkles. Hatch-animation egg `PetSystem.Eggs.Frost` matches (old `Egg2` model replaced)
- **Egg 2 ("Frost") unlocked** — cost **150**: Penguin (Common 45%, x6), Seal (Rare 35%, x8), Polar Bear (Epic 17%, x12), Ice Dragon (Legendary 3%, x25). Odds tested over 10,000 rolls: 45.3 / 35.0 / 16.7 / 3.0 %
- 4 new pet models: Penguin (blue scarf), Seal (beach ball on its nose), Polar Bear (blue beanie + pompom), Ice Dragon (wings, glowing horns, crystal spikes)
- Egg display names now **"Egg 1"** / **"Egg 2"** (signs + panels) until they get real names
- `EggConfig`: new pets/egg, `EggOrder`, `PetSource(petName)`
- **Pet Dex** tab on the Pets page (tabs **Pets | Pet Dex** top-right): all pets grouped by egg; uncollected = black silhouette + "?" + "???" + "x?"; shows rarity, chance %, which egg; "Collected N / 8"
- Server `PetInventory` tracks a new `Discovered` attribute (every pet type you've ever had, even if deleted)
- `EggPanelClient`: egg menu hides while the Pets page is open (fixes B11)
- Tested: 3× Egg 2 hatch; Discovered updates; Pet Dex shows 3/8 with silhouettes; no console errors

## 2026-12-04 (3 pm) — Bigger hatch, synced spinning, side detail, delete amounts, floating eggs
- **Hatch screen bigger** (`EggHatchClient`): eggs/pets sized by screen height (1 egg 74%, 3 eggs 56%), camera closer, text bigger; reveal shows 2.4 s
- **Hatched pets** face the camera for 0.6 s, then **all spin the same way at the same time** (shared angle, `SPIN_SPEED = 2.2`)
- **Pets page** (`PetsInventoryClient`):
  - every pet on the page (cards + detail) uses one shared angle: faces the screen when the page opens, then all turn together
  - clicking a pet opens the **detail panel to the right** of the list (whole page shifts left to stay centred); selected card gets a white border; X closes the detail
  - **delete an amount**: − / number box / + (typed amounts are clamped to 1…owned) → **Delete** → "Are you sure? Delete 2 Dogs?" Yes/No
  - **Delete All** → "Delete ALL? Delete all 5 Dogs?" Yes/No ("This can't be undone!")
- **Server** (`PetInventory`): `Delete` takes an amount (clamped), new `DeleteAll`; non-number amounts rejected
- **Eggs float**: pedestals, prongs, studs and number plates removed; eggs raised (bottom at y≈4.2) and bob higher (`EggStandFX`); round pads kept; signs raised
- Tested: 3-egg hatch on screen; delete 2 / 99 (clamped) / bad amount / Delete All via the server; side panel + synced spin on screen

## 2026-12-04 (evening) — Equip, follow, Pets page v2, new stands
- **Cuter pets** (`PetSystem.Pets`): bigger heads, big eyes with shine, blush; Dog collar + gold tag + floppy ears, Cat stripes/whiskers/pink ears, Fox white cheeks + tail tip, Turtle layered shell with plates
- **Equipping** — new server script `PetInventory` + `PetSystem.PetAction` RemoteFunction (Equip, Unequip, EquipBest, UnequipAll, Delete)
  - Max **3** equipped (`EggConfig.MaxEquipped`); duplicates allowed up to how many you own
  - **Boosts add together**: e.g. Fox x3 + Dog x2 = x5; nothing equipped = x1 (`EggConfig.EquippedMultiplier`)
  - Newly hatched pets **auto-equip** into free slots
  - New player attribute `EquippedPets` (JSON list); `PunchRelay` no longer sets `PunchMultiplier` (PetInventory does)
- **Pets follow you** — new `PetFollowClient`: every player's equipped pets walk on the ground behind them (3 slots), hop while moving, face where they go, 0.75 size
- **Pets page v2** (`PetsInventoryClient` rewritten): **paw-print** button; green EQUIPPED tag + green border on equipped cards (equipped sorted first); "Equipped N/3"; **Equip Best** bottom-left, **Unequip All** bottom-right; click a card → **detail view** (big rotating pet, rarity, boost, owned/equipped, Equip/Unequip, red **Delete** with "Sure?" + Cancel, Back)
- **Egg stands rebuilt** (same names/attributes): tiered round pedestal, neon glow ring, studs, 4 prongs with glowing tips, glossy egg with shine + sparkles, eggs bob/sway/spin (`EggStandFX`), round glowing pads with an arrow (`OpenPad` is now an invisible 8×8 trigger), old `OpenPadInner`/`Trim`/`Pad` removed (stand parts in a `Deco` model)
- Tested: auto-equip on hatch; Equip Best → Turtle, Turtle, Fox = x12; equip when full refused; delete removes and unequips; bad actions rejected; 3 pets followed the player; panel + detail view checked on screen

## 2026-12-04 (later) — Pets tab
- New **Pets button** on the left of the screen (dog picture, orange, studded-game style) — also opens with **P**
- **Pets panel** (same style as the egg panel): one card per pet type you own — 3D pet on a rarity-coloured circle, rarity label, name, yellow "x2 Punches" boost, owned count "x3"
- Sorted by best boost, then rarity; header shows "Pets: N   Best boost: xN"; empty message if you have none
- New pets: red **count badge** on the button + **NEW!** tag on the card until you close the panel
- Script: `PetsInventoryClient` (StarterPlayerScripts) — [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]
- Tested: hatched 3 eggs → badge "3" → panel showed Turtle (x4.5), Fox (x3), Dog (x2)

## 2026-12-04 (afternoon) — Pet punch multipliers
- **Pets now boost punches** ([[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]): Dog **x2**, Cat **x2**, Fox **x3**, Turtle **x4.5**
- Rule for now: each punch gives your **best owned pet's** multiplier (no pets = x1); boosts don't stack. Will switch to equipped pets later.
- New player attribute `PunchMultiplier` (server keeps it in sync with the Pets folder)
- +1 popup → **+N popup** (+2, +3, +4.5)
- Egg panel shows each pet's boost (yellow "x2"); hatch reveal shows "x3 Punches"
- Fixed [[Boxing Simulator/Bugs|Bugs]] B3 (popup glove icon now from `PetSystem.GloveIcon`)
- Tested: x3 → 4 punches = 12; x4.5 popups shown; multiplier updates as pets are gained/lost
- Connected tools checked: **Blender** ✅, **Figma** ✅ (View seat — may not be able to edit)

## 2026-12-04 — Vault rebuild
- Restructured this Obsidian vault using [[Boxing Simulator/References/R09 Vault Setup Prompt|R09 Vault Setup Prompt]]: game folder with **00 Start Here / Game Idea / Bugs / Changelog**, **Systems**, **Scripts**, **References** folders, top-level **Inbox**, **_Templates**
- Added Claude's 5 working rules to [[Boxing Simulator/00 Start Here|00 Start Here]]
- Filed all 9 earlier references (R01–R09) with breakdown notes + research
- Exported notes for all 13 scripts; logged 6 bugs found in a script review → [[Boxing Simulator/Bugs|Bugs]]
- Name discussion → `[🥊] Boxing Simulator`, no "!" ([[Boxing Simulator/Systems/Name & Marketing|Name & Marketing]])
- *No in-game changes this session.*

## 2026-12-03 — Cliffs, oval spawn, eggs & pets
**Map** ([[Boxing Simulator/Systems/Map & World|Map & World]])
- Flat walls → **terraced blocky cliffs** with trees ([[Boxing Simulator/References/R05 Terraced Spawn Cliffs|R05]]), then mostly-dirt with thin grass
- Cliffs moved in 2 squares; **dirt pillars** beside the gate
- Floor squares halved to **8 studs**; ~560 **decorations**
- Spawn reshaped into an **oval bowl** ([[Boxing Simulator/References/R06 Oval Spawn Bowl|R06]]); gate narrowed to 96

**Eggs & pets** ([[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]])
- Dog/Cat/Fox/Turtle pets; Basic Egg 25 punches (40/40/15/5)
- Incubators + prompts → **big eggs on pedestals** + proximity panel ([[Boxing Simulator/References/R07 Egg Panel Video|R07]])
- **Standing pads**; panel restyled ([[Boxing Simulator/References/R08 Egg Panel UI|R08]]); solid-colour eggs; bigger hatch egg

**Tools** — [[Boxing Simulator/Systems/Dev Panel|Dev Panel]]

## 2026-12-02 — First build
**World**
- Baseplate → grass → studded checkerboard ([[Boxing Simulator/References/R01 Studded Checker Grass|R01]])
- Boxing rings (many layouts), gold corners, punching bags, weight benches → later **removed**
- Boundary hills → studded grass/dirt cube walls ([[Boxing Simulator/References/R03 Grass and Dirt Block Wall|R03]]) → thick walls ([[Boxing Simulator/References/R02 Wall Layout Sketch|R02]])
- No shadows, flat **baby-blue sky**
- **Area 1 gate** ([[Boxing Simulator/References/R04 Area Gate Sign|R04]]): price 250, moved south

**Gameplay**
- 2× walk speed · boxing gloves · 3-hit punch combo · +1 popup · punch counter · working Buy button
- Saved to Roblox as **"Boxing fighter"**
