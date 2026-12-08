---
tags: [boxing-sim, start-here]
updated: 2026-12-06
---
# 00 Start Here — 🥊 Boxing Simulator

> **Claude: read this note first, every chat, before doing anything else.** Then follow the [[#Rules for Claude]].

> Then read [[Boxing Simulator/Preferences & Lessons|Preferences & Lessons]]: James's design rules and lessons learned.

## What the game is
A Roblox **punching simulator**. Players punch to earn **Punches** (the currency), spend them to **hatch pets from eggs** and **buy their way into new areas**.
Core loop: **Punch → earn Punches → hatch eggs → unlock areas → repeat.**
Full pitch: [[Boxing Simulator/Game Idea|Game Idea]]

|              |                                                                         |
| ------------ | ----------------------------------------------------------------------- |
| Roblox place | **Boxing fighter** — place ID `103962998871166`, universe `10780645751` |
| Planned name | `[🥊] Boxing Simulator`                                                 |
| Studio file  | Saved to Roblox (open from Studio → My Games)                           |
| Avatars      | R15 · 2× walk speed                                                     |
| Grid         | 8-stud floor squares and cliff blocks                                   |

## What's done ✅
- **World:** oval spawn bowl, terraced dirt/grass cliffs, trees, ~560 decorations, studded checker floor, flat baby-blue sky, no shadows → [[Boxing Simulator/Systems/Map & World|Map & World]]
- **Combat feel:** red cartoon gloves on everyone, 3-hit punch combo (jab/cross/hook), +N popup → [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]]
- **Currency:** server-counted Punches + middle-right counter → [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]]
- **Eggs & pets:** 4 eggs floating above round pedestals with glowing pads; **all 4 eggs work** — Egg 1 (25), icy Egg 2 (2,500), Egg 3 (25,000), Egg 4 (250,000); OPEN 1 / OPEN 3 panel, hatch animation, **16 smooth Blender-made pets** with **punch multipliers** (Egg 1: Dog/Cat x2, Fox x3, Turtle x4.5 · Egg 2: Penguin x6, Seal x8, Polar Bear x12, Ice Dragon x25 · Egg 3: Bat x15, Owl x20, Unicorn x30, Kitsune x60 · Egg 4: Kangaroo x45, Gorilla x60, Lion x90, Phoenix x180 — Ice Dragon, Bat and Phoenix **fly**), **equip up to 3** (boosts add together), **pets follow you**, and a **Pets page** (paw button) with **Pets / Pet Dex tabs**, Equip Best, Unequip All and a side detail panel (delete an amount / Delete All with confirm) → [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]
- **Fighting areas:** **10 stud-themed areas** past the spawn (Street Gym → Beach → Desert → Jungle → Snow → Haunted → Candy → Volcano → Cyber City → Galaxy), each with **3 grunts + 1 boss** (20 Blender enemies), real-time brawl combat (punch them, they chase and hit back, health bars, damage numbers), new **💎 Gems** currency from kills, gates need the previous boss + punches → [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]], [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]]
- **Rebirths:** spend punches (10k, 40k, 90k…) to reset punches for a permanent **+50% punch boost** each; keeps pets & areas; Rebirth button + panel + celebration; leaderboard shows Punches & Rebirths → [[Boxing Simulator/Systems/Rebirths|Rebirths]]
- **Stats page:** spend 💎 Gems on Strength, Health, Speed, Punch Power and Gem Finder (dumbbell button or **T**) → [[Boxing Simulator/Systems/Stats|Stats]]
- **Saving:** DataStore saves punches, gems, pets (+ equipped), Pet Dex, rebirths, bosses, areas and stats → [[Boxing Simulator/Systems/Saving|Saving]]
- **Areas sealed:** studded land ridges at every gate up past the cliff tops, plus a server guard that sends you back if you're in an area you haven't bought; area-name banner when you enter
- **Dev tools:** DEV panel to add punches and **give yourself any pet** (x1/x5/x10, remove all) → [[Boxing Simulator/Systems/Dev Panel|Dev Panel]]

## What's next ⏭️
1. **Publish + test saving live** (or turn on Studio API access) — saving can't run in Studio until Game Settings → Security → *Enable Studio Access to API Services* is on
2. **Balance the fights and stat prices** (enemy health vs. player damage per area; gem costs)
4. Fix open bugs → [[Boxing Simulator/Bugs|Bugs]]
5. Thumbnail, icon, rename → [[Boxing Simulator/Systems/Name & Marketing|Name & Marketing]]

## Rules for Claude
*(Follow these in every chat.)*
1. **Whenever I send a reference image, video or link, save it into the [[#References|References]] folder and create a note for it.** Use [[_Templates/Reference Template|Reference Template]].
2. **In that note, describe what's in it, study it, and break down how it would work in Roblox** — mechanics, UI, layout, style and scripting ideas.
3. **Research anything you don't recognize** (like the game it's from, or how a feature is usually built) and add what you find **with sources**. If something can't be identified, say so.
4. **Add a short "Takeaways for Boxing Simulator" section**, and **link the note to any related Systems notes**.
5. **After every session, update this note (00 Start Here), the [[Boxing Simulator/Changelog|Changelog]] and [[Boxing Simulator/Bugs|Bugs]].**

**Always read "00 Start Here" before doing anything else.**

Working conventions (learned the hard way — see [[Boxing Simulator/Scripts/Roblox Studio Gotchas|Roblox Studio Gotchas]]):
- Studio must be in **Edit mode** to change things; stop playtests first.
- Big changes can't always be undone cleanly with Ctrl+Z → remind the user to **save (Ctrl+S)** after big changes.
- Keep new builds on the **8-stud grid** and in the [[Boxing Simulator/Systems/Style Guide|Style Guide]] look.

## Map of this vault
**Game notes:** [[Boxing Simulator/Game Idea|Game Idea]] · [[Boxing Simulator/Bugs|Bugs]] · [[Boxing Simulator/Changelog|Changelog]] · [[Inbox]]

### Systems
- [[Boxing Simulator/Systems/Map & World|Map & World]]
- [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]]
- [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]]
- [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]
- [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]]
- [[Boxing Simulator/Systems/Rebirths|Rebirths]]
- [[Boxing Simulator/Systems/Combat & Enemies|Combat & Enemies]]
- [[Boxing Simulator/Systems/Stats|Stats]]
- [[Boxing Simulator/Systems/Saving|Saving]]
- [[Boxing Simulator/Systems/Glove Shop|Glove Shop]]
- [[Boxing Simulator/Systems/Daily Rewards|Daily Rewards]]
- [[Boxing Simulator/Systems/Leaderboards|Leaderboards]]
- [[Boxing Simulator/Systems/Dev Panel|Dev Panel]]
- [[Boxing Simulator/Systems/Style Guide|Style Guide]]
- [[Boxing Simulator/Systems/Name & Marketing|Name & Marketing]]

### Scripts
- [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] (every script, remote and attribute)
- [[Boxing Simulator/Scripts/Roblox Studio Gotchas|Roblox Studio Gotchas]]

### References
- [[Boxing Simulator/References/R01 Studded Checker Grass|R01 Studded Checker Grass]]
- [[Boxing Simulator/References/R02 Wall Layout Sketch|R02 Wall Layout Sketch]]
- [[Boxing Simulator/References/R03 Grass and Dirt Block Wall|R03 Grass and Dirt Block Wall]]
- [[Boxing Simulator/References/R04 Area Gate Sign|R04 Area Gate Sign]]
- [[Boxing Simulator/References/R05 Terraced Spawn Cliffs|R05 Terraced Spawn Cliffs]]
- [[Boxing Simulator/References/R06 Oval Spawn Bowl|R06 Oval Spawn Bowl]]
- [[Boxing Simulator/References/R07 Egg Panel Video|R07 Egg Panel Video]]
- [[Boxing Simulator/References/R08 Egg Panel UI|R08 Egg Panel UI]]
- [[Boxing Simulator/References/R09 Vault Setup Prompt|R09 Vault Setup Prompt]]
- [[Boxing Simulator/References/R10 Rebirth Button|R10 Rebirth Button]]
- [[Boxing Simulator/References/R11 Steps Upgrade Pads|R11 Steps Upgrade Pads]]
- [[Boxing Simulator/References/R12 Daily Login Panel|R12 Daily Login Panel]]
- [[Boxing Simulator/References/R13 Rebirth Before After Panel|R13 Rebirth Before After Panel]]
- [[Boxing Simulator/References/R14 Leaderboards Row|R14 Leaderboards Row]]
- [[Boxing Simulator/References/R15 Hunter Power Stands|R15 Hunter Power Stands]]
- [[Boxing Simulator/References/R16 Rebirth Panel Power|R16 Rebirth Panel Power]]
- [[Boxing Simulator/References/R17 Grassy Stud Track|R17 Grassy Stud Track]]
- [[Boxing Simulator/References/R18 Spider Boss Cave|R18 Spider Boss Cave]]
- [[Boxing Simulator/References/R19 Daily Rewards Timers|R19 Daily Rewards Timers]]
- [[Boxing Simulator/References/R20 OP Egg Promo Pet|R20 OP Egg Promo Pet]]
- [[Boxing Simulator/References/R21 Food Tables Wins Unlocks|R21 Food Tables Wins Unlocks]]
- [[Boxing Simulator/References/R22 Spin Wheel|R22 Spin Wheel]]
- [[Boxing Simulator/References/R23 Spin Timer Button|R23 Spin Timer Button]]
- [[Boxing Simulator/References/R24 Stud Rebirth Panel|R24 Stud Rebirth Panel]]
- [[Boxing Simulator/References/R25 Egg Row Normal to Celestial|R25 Egg Row Normal to Celestial]]
- [[Boxing Simulator/References/R26 Bamboo Egg Panel|R26 Bamboo Egg Panel]]
- [[Boxing Simulator/References/R27 Slide Hub Tutorial|R27 Slide Hub Tutorial]]
- [[Boxing Simulator/References/R28 Worlds Portal|R28 Worlds Portal]]
- [[Boxing Simulator/References/R29 Rebirths Trophies Heat Boards|R29 Rebirths Trophies Heat Boards]]
- [[Boxing Simulator/References/R30 Knife Upgrade Pads|R30 Knife Upgrade Pads]]
- [[Boxing Simulator/References/R31 Free Potions Gift Pad|R31 Free Potions Gift Pad]]
- [[Boxing Simulator/References/R32 Free Potions Panel|R32 Free Potions Panel]]
- [[Boxing Simulator/References/R33 Free Rewards Playtime Gifts|R33 Free Rewards Playtime Gifts]]
- [[Boxing Simulator/References/R34 Rebirth Chakra Panel|R34 Rebirth Chakra Panel]]
- [[Boxing Simulator/References/R35 Pets Panel Equip Best Fuse|R35 Pets Panel Equip Best Fuse]]
- [[Boxing Simulator/References/R36 Anime Hub HUD|R36 Anime Hub HUD]]
- [[Boxing Simulator/References/R37 Daily Rewards Claim All OP|R37 Daily Rewards Claim All OP]]
- [[Boxing Simulator/References/R38 Playtime Rewards Timers|R38 Playtime Rewards Timers]]
- [[Boxing Simulator/References/R39 Quests Daily|R39 Quests Daily]]
- [[Boxing Simulator/References/R40 Quests Weekly Gift Banner|R40 Quests Weekly Gift Banner]]
- [[Boxing Simulator/References/R41 Daily Rewards Stud Cards Star Egg|R41 Daily Rewards Stud Cards Star Egg]]
- [[Boxing Simulator/References/R42 Store Pro Pack Speed Wins|R42 Store Pro Pack Speed Wins]]
- [[Boxing Simulator/References/R43 Store Storage Lucky Equip Passes|R43 Store Storage Lucky Equip Passes]]
- [[Boxing Simulator/References/R44 Training Zones Passes|R44 Training Zones Passes]]
- [[Boxing Simulator/References/R45 Boosters Strength Potions|R45 Boosters Strength Potions]]
- [[Boxing Simulator/References/R46 Fuse Machine Model|R46 Fuse Machine Model]]
- [[Boxing Simulator/References/R47 Fuse Machine Panel|R47 Fuse Machine Panel]]
- [[Boxing Simulator/References/R48 Castle Leaderboards|R48 Castle Leaderboards]]
- [[Boxing Simulator/References/R49 Boss Timer Banner|R49 Boss Timer Banner]]
- [[Boxing Simulator/References/R50 Limited Stock Pet|R50 Limited Stock Pet]]
- [[Boxing Simulator/References/R51 Stickman Hub Full HUD|R51 Stickman Hub Full HUD]]
- [[Boxing Simulator/References/R52 Street Thug Health Bars|R52 Street Thug Health Bars]]
- [[Boxing Simulator/References/R53 Guardian Stands|R53 Guardian Stands]]
- [[Boxing Simulator/References/R54 Daily Rewards Celestial Egg|R54 Daily Rewards Celestial Egg]]
- [[Boxing Simulator/References/R55 Side Button Grid|R55 Side Button Grid]]
- [[Boxing Simulator/References/R56 Store Celestial Egg Starter Pack|R56 Store Celestial Egg Starter Pack]]
- [[Boxing Simulator/References/R57 Icon Sheet Flat Shaded|R57 Icon Sheet Flat Shaded]]
- [[Boxing Simulator/References/R58 Icon Sheet Glossy|R58 Icon Sheet Glossy]]
- [[Boxing Simulator/References/R59 Icon Sheet Colour Mono|R59 Icon Sheet Colour Mono]]
- [[Boxing Simulator/References/R60 Icon Sheet Glossy Tiles|R60 Icon Sheet Glossy Tiles]]

## Last session
**2026-12-07 (6:30 pm)** — Shop gloves rebuilt in Blender; top 4 gloves get particles/lights/spin (Champion cycles rainbow, also on your hands); Frostbite (snow) and Mystic (magic sparkles + orbiting stars) eggs get effects and pulsing glow.

**2026-12-07 (5:45 pm)** — Real sky with clouds; spawn oval made bigger with new terraces; leaderboards moved into the oval (west side); gloves on a two-row stage (east side); rebirth symbol now red/white arrows like the references.

**2026-12-07 (evening)** — Eggs named (Basic / Frostbite / Mystic / Champion) with new Blender models for the last three; a **mystery pet** in every egg (??? chance); new **Rebirth page + spinning symbol**; **Glove Shop** with 10 gloves; **Daily Rewards** 1–7; spawn made bigger with a **Leaderboard corner** (Punches, Gems, Robux Spent, Rebirths). See [[Boxing Simulator/Systems/Glove Shop|Glove Shop]], [[Boxing Simulator/Systems/Daily Rewards|Daily Rewards]], [[Boxing Simulator/Systems/Leaderboards|Leaderboards]].

**2026-12-07 (6:30 pm EST)** — Filed 15 references **R42–R56** from a stickman fighting sim: Robux store (Pro/Starter packs, passes, training zones, boosters, Robux eggs), Fuse Machine + panel, castle leaderboards, boss timer with paid skip, limited-stock pet, full HUD, guardian stands, Celestial Egg daily rewards.

**2026-12-07 (7:30 pm)** — Rewards page redesigned (sunburst stud cards, LOCKED/CLAIM!, OP Day 7) + new **Playtime** tab (10 gifts, CLAIM ALL), "!" badges + gift-ready banner, drawn stat icons, real gem icon. Filed R33–R41 (5 repeats skipped).

**2026-12-07 (later)** — Filed 8 more references **R25–R32** (named egg row, egg panel with rarity splats + Auto/Luck, slide hub with tutorial arrows + Friend Boost, Worlds portal, 3 leaderboards, knife upgrade pads, Free Potions gift + panel).

**2026-12-07** — Filed 14 new references **R11–R24** (step pads, daily login/rewards, rebirth Before→After panels, leaderboards, power stands, grassy stud track, spider boss cave, OP pet promo, food unlock tables, spin wheel + timer, stud-textured rebirth panel), each with a note: what's in it, how it'd work in Roblox, research, takeaways. Idea list from them: daily rewards, global leaderboards, Before→After rebirth panel, spin wheel, glove shop, tutorial hints.

**2026-12-06 (11:25 pm)** — Yellow road dashes removed from Area 1.

**2026-12-06 (11:20 pm)** — Area 1 hilltops are now road (asphalt + yellow dashes); every area's land uses the same colours on both sides and the checker pattern runs through all of it.

**2026-12-06 (11:10 pm)** — Glass barriers removed; every gate now has spawn-style cliff walls (48 high, themed checker + top) on both sides.

**2026-12-06 (11 pm)** — See-through glass barriers at every gate line (instead of invisible walls) and 16 themed decorations on the hilltops of each area.

**2026-12-06 (10:50 pm)** — Area 1 cliffs now a lighter brick-red checker with green grass on every top.

**2026-12-06 (10:45 pm)** — Gate walls removed for good (don't add visible walls by the gates); invisible blockers + AreaGuard keep the areas sealed. Themed land tops kept.

**2026-12-06 (10:40 pm)** — Gate walls restored; every area's land now has a themed top (grass, sand, snow, moss, frosting, lava, neon, cosmic) in a different colour from the mountain.

**2026-12-06 (10:30 pm)** — Removed the block walls beside the gates (replaced by invisible blockers, AreaGuard still on) and gave the Area 1 cliffs green grass tops.

**2026-12-06 (10:20 pm)** — Removed the top "bars" from all area cliffs (caps merged into the blocks below) and cleaned up the gate-wall colours so no land overlaps.

**2026-12-06 (10 pm)** — Removed the bars over the gates and fixed the flickering gate walls (rebuilt as cliff-style stud columns that don't overlap the cliffs).

**2026-12-06 (late night)** — **Stats page** (dumbbell button / T): spend Gems on 5 stats that boost damage, max HP, walk speed, punches per click and gems. **Saving** with a DataStore (autosave 60 s, on leave, on shutdown; never saves over data that failed to load). **Areas sealed off**: studded land ridges at all 10 gates (to y 72, over the cliff tops) + `AreaGuard` server check. **Simpler Rebirth icon** (one white circular arrow) and a **subtle stud grid** behind the Pets, Rebirth and Stats buttons. Polish: themed tree colours per area, area-name banner, enemies no longer stack, light colour correction. Tested in a playtest; saving needs Studio API access to test.

**2026-12-06 (night)** — Built **10 fighting areas** with **combat**: 20 new **Blender enemies** (10 grunts + 10 bosses, all in boxing gloves) imported via Import 3D; each area recoloured to its own **stud theme** with props, a raised **boss stage** and a **gate** (needs previous boss + punches). Server AI chases/winds up/punches; your punches deal 10 × punch power; health bars, damage numbers, hit flashes, poofs; **Gems** currency + counter + health bar; BOSS DEFEATED banner; max health +50 per boss. Tested in Areas 1, 2, 6, 10 (kill → gems, boss → unlock Area 2, buy Area 2). No errors.

**2026-12-06** — **All 16 pets are now smooth Blender models** (8 refined + 8 new), imported via Import 3D and coloured by part. **Eggs 3 and 4 are live**: Egg 3 (25,000: Bat, Owl, Unicorn, Kitsune) and Egg 4 (250,000: Kangaroo, Gorilla, Lion, Phoenix). Bat and Phoenix fly with flapping wings. Pet Dex shows all 16, DEV panel lists them all. Tested: odds, 3× Egg 4 hatch, flying pets, x240 stacked boost, Dex, signs.

**2026-12-04 (4:20 pm)** — Rebirth icon redrawn to match R10 (clockwise red/white chunky arrows) and the Pets + Rebirth buttons made more vibrant. Icon image saved in `Game Assets/RebirthIcon.png`.

**2026-12-04 (4:10 pm)** — Rebirth button restyled from [[Boxing Simulator/References/R10 Rebirth Button|R10]]: pink gradient tile, red/white circular-arrows icon, "Rebirth" label, tilted progress **%** in the top-right (green + pulsing at 100%). Rebirth progress bar now pink.

**2026-12-04 (4 pm)** — Added **Rebirths**: purple Rebirth button under Pets (or **B**), panel with cost + progress bar, click twice to rebirth, celebration with confetti. Costs 10k × (n+1)², each rebirth = +50% punches (multiplies with pets). Keeps pets and areas. Leaderboard now shows Punches and Rebirths. Tested: rebirth at 11,500 → punches 0, x1.5, 4 punches = 6.

**2026-12-04 (3:50 pm)** — Fixed the hatch screen cutting off the egg: the camera now backs up to fit the whole egg / pet. Tested with Egg 2.

**2026-12-04 (3:45 pm)** — **Ice Dragon flies** (hovers, flaps its wings); egg cost numbers are **white**; **Egg 2 now costs 2,500**. Tested in a playtest.

**2026-12-04 (3:40 pm)** — DEV panel now has a **Give Pets** picker (x1/x5/x10, every pet with an icon) and **Remove All My Pets**. Server-checked via the new `DevGivePet` remote. Tested with an Ice Dragon.

**2026-12-04 (3:30 pm)** — **Pedestals** back under all 4 eggs (round tiered, glowing top, eggs float ~2 studs above). **Blue egg made cooler**: see-through ice-crystal shell with a glowing core, ice spikes around the pedestal, 6 orbiting ice shards, snow. **Egg 2 works**: 150 punches — Penguin (Common 45%, x6), Seal (Rare 35%, x8), Polar Bear (Epic 17%, x12), Ice Dragon (Legendary 3%, x25). Eggs are labelled **Egg 1 / Egg 2** for now. **Pet Dex tab** on the Pets page: every pet by egg, uncollected ones blacked out with "?" and "???", chance %, which egg, "Collected N / 8". Egg menu now hides while the Pets page is open (B11 fixed). Tested in a playtest.

**2026-12-04 (3 pm)** — **Bigger hatch screen** (eggs/pets sized to the screen height) and hatched pets **face you, then all spin together**. Pets page: every pet faces the screen when opened, then they all turn in sync; clicking a pet opens its **detail panel to the right** of the list (list stays visible, selected card gets a white border); delete now has a **− [amount] +** box and **Delete All**, both with an "Are you sure?" screen. **Egg holders removed** — eggs float and bob above their pads. Tested in a playtest.

**2026-12-04 (evening)** — Big pets upgrade: **cuter pet models** (big heads, shiny eyes, blush, collar/stripes/tail tips); **equip up to 3 pets** (server-checked) and their boosts **add together** (none = x1); new pets auto-equip into free slots; **pets follow you** on the ground, hopping, for every player; **Pets page** rebuilt with a **paw-print button**, EQUIPPED tags, "Equipped N/3", **Equip Best** (bottom-left) and **Unequip All** (bottom-right); click a pet → **detail view** with a big rotating pet, Equip/Unequip and **Delete** (asks "Sure?"). **Egg stands rebuilt**: tiered round pedestals with glow rings, prongs cradling a glossy bobbing egg with sparkles, round glowing pads with an arrow. Tested in a playtest.

**2026-12-04 (later)** — Added the **Pets tab**: a "Pets" button on the left (press **P** too) opens a panel with a card per owned pet — 3D pet on its rarity colour, rarity, name, punch boost and how many you own; sorted best boost first; header shows total pets and best boost. Newly hatched pets show a red count on the button and a NEW! tag. Tested: hatched 3 eggs → badge "3" → panel listed Turtle, Fox, Dog.

**2026-12-04 (afternoon)** — Added **pet punch multipliers**: Dog x2, Cat x2, Fox x3, Turtle x4.5. Each punch now gives your **best owned pet's** multiplier (no pets = x1). The +N popup, egg panel (yellow "x2" etc.) and hatch reveal ("x3 Punches") show it. Fixed bug B3 (popup glove icon). Tested in a playtest. Also confirmed Blender and Figma are connected.

*Earlier 2026-12-04:* rebuilt this vault from [[Boxing Simulator/References/R09 Vault Setup Prompt|R09]] and filed references R01–R09.
