---
tags: [boxing-sim, combat, enemies, gems]
---
# Combat & Enemies
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ Working (added 2026-12-06) in all 10 areas. ⚠️ Gems / boss progress not saved yet (B2). Balance is a first guess.

## How fighting works (real-time brawl)
- Each area has **3 grunts** (same type) and **1 boss** on a raised stud stage at the far end.
- Enemies notice you when you're **inside their area** and within ~70 studs, **chase you**, **wind up** (≈0.45 s, arm pulls back) and **punch**. Step away during the wind-up to dodge.
- **You attack with your normal punch combo.** A punch hits the closest enemy in front of you within reach (~6.5 studs past its edge).
- **Your damage per punch = 10 × punch power** (equipped pets' boost × rebirth boost) — pets and rebirths make you stronger in fights too.
- Hit enemies flash white, get a small knockback and show a yellow **damage number**. Health bars float over every enemy (bosses: 👑 name, red bar).
- **Your health:** 100 + **50 per boss beaten**; normal Roblox regen. Health bar under the Gems counter; screen flashes red + shakes when hit. Knocked out → you respawn at the start.
- Grunts respawn **8 s** after dying, bosses **30 s**.

## Rewards — 💎 Gems (new currency)
- Every enemy drops **Gems** to **everyone who hit it** in the last 30 s. Grunt = **2 × area**, boss = **30 × area**.
- Gems counter (cyan diamond) under the Punches counter; `+N Gems` popup; leaderboard shows Gems. **No use yet** — planned for later.
- **First win against each boss** (in order) raises `BossesBeaten` → unlocks buying the next gate + more max health. Big **BOSS DEFEATED!** banner says which area you can unlock next.

## The 10 areas
Each area is 88 studs long (11 tiles) in the corridor south of the spawn; a gate at its start. Everything is stud-themed (studded floor tiles, studded cliffs, stud-block props).

| # | Area | Grunt (×3) | Boss | Gate price | HP grunt / boss | Damage grunt / boss | Gems grunt / boss | Theme |
|---|---|---|---|---|---|---|---|---|
| 1 | **Street Gym** | Street Thug | Big Tony | 250 | 150 / 1,500 | 6 / 15 | 2 / 30 | grey concrete, red brick walls, punching bags, dumbbells, cones |
| 2 | **Sunny Beach** | Crab Brawler | Shark Champ | 1,500 | 390 / 3,900 | 10 / 25 | 4 / 60 | sand, palm trees, beach umbrellas, beach balls |
| 3 | **Dusty Desert** | Scorpion | Pharaoh Mummy | 6,000 | 1,014 / 10.1K | 14 / 35 | 6 / 90 | orange sand, cacti, stepped pyramids, rocks |
| 4 | **Wild Jungle** | Monkey | Croc King | 25,000 | 2,636 / 26.4K | 18 / 45 | 8 / 120 | deep green, big trees, bushes, flowers |
| 5 | **Frosty Peaks** | Snowman | Yeti | 100,000 | 6,855 / 68.5K | 22 / 55 | 10 / 150 | snow + ice walls, snowy pines, ice crystals |
| 6 | **Haunted Hollow** | Skeleton | Ghost King | 400,000 | 17.8K / 178.2K | 26 / 65 | 12 / 180 | purple dusk, gravestones, dead trees, glowing pumpkins |
| 7 | **Candy Land** | Gummy Bear | Cake Golem | 1,500,000 | 46.3K / 463.4K | 30 / 75 | 14 / 210 | pink frosting, candy canes, lollipops, gumdrops |
| 8 | **Volcano Core** | Lava Blob | Magma Golem | 5,000,000 | 120.5K / 1.2M | 34 / 85 | 16 / 240 | dark rock, glowing lava pools, rock spires |
| 9 | **Cyber City** | Boxing Bot | Mecha Boxer | 15,000,000 | 313.2K / 3.1M | 38 / 95 | 18 / 270 | navy metal, neon pillars, server boxes, holo signs |
| 10 | **Galaxy Arena** | Alien | Galaxy Emperor | 50,000,000 | 814.4K / 8.1M | 42 / 105 | 20 / 300 | deep purple, glowing crystals, floating planets, stars |

Formulas (in `AreaConfig.Stats`): grunt HP = 150 × 2.6^(n−1), boss HP = 10 × grunt; grunt damage = 6 + 4(n−1), boss = 15 + 10(n−1); grunt speed 14, boss 11 (players run 32).

## Enemy models
- 20 Blender models (`Game Assets/BoxingSimEnemies.blend` → `.fbx`, colours in `enemy_colors.json`), imported with Import 3D, stored in `ReplicatedStorage.Enemies`. ≈97k triangles total.
- Everyone wears boxing gloves. Parts named `L_…`/`R_…` are the arms (swing for punches), `LL_…`/`RL_…` the legs (step when walking); `ShoulderL/R`, `HipL/R` attributes hold the pivots. Glowing bits are Neon.
- Grunts ≈ 4.5–6 studs tall, bosses ≈ 11–13.5 (scaled ×2.3).

## How it's built
| Piece | Where | Job |
|---|---|---|
| [[Boxing Simulator/Scripts/AreaConfig|AreaConfig]] | ReplicatedStorage (ModuleScript) | Area list, themes, enemy stats, gate prices, damage/health formulas |
| [[Boxing Simulator/Scripts/EnemyManager|EnemyManager]] | ServerScriptService | Spawns invisible hitboxes in `Workspace.Enemies`, AI (chase/attack/return), hits, rewards, respawns, max health, Gems leaderstat |
| [[Boxing Simulator/Scripts/EnemyClient|EnemyClient]] | StarterPlayerScripts | Draws the models on the hitboxes with animations, health bars, hit flash, damage numbers, poof |
| [[Boxing Simulator/Scripts/CombatHUD|CombatHUD]] | StarterPlayerScripts | Gems counter, health bar, hurt flash/shake, reward popups, boss banner |
| `PlayerPunched` | ServerStorage (BindableEvent) | Fired by [[Boxing Simulator/Scripts/PunchRelay|PunchRelay]] on every punch |
| `EnemyReward` | ReplicatedStorage (RemoteEvent) | Server → client reward info |
| `Workspace.EnemySpawns` | 40 invisible parts | `Grunt`/`Boss` + `Area` attribute |
| `Workspace.Areas` | folders | Boss stages, props, end wall |

Player attributes: `Gems`, `BossesBeaten` (0–10).

## Related
- [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] · [[Boxing Simulator/Systems/Map & World|Map & World]] · [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] · [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]

## My notes
-
