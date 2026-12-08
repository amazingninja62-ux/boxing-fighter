---
tags: [boxing-sim, scripts]
---
# Scripts Index
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

Every script and remote in the game, and where it lives in Roblox Studio.

## One note per script
- [[Boxing Simulator/Scripts/PetsInventoryClient|PetsInventoryClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/PetInventory|PetInventory]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/Rebirths|Rebirths]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/PlayerData|PlayerData]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/AreaGuard|AreaGuard]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/StatUpgrades|StatUpgrades]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/StatsClient|StatsClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/StatsConfig|StatsConfig]] — ModuleScript, `ReplicatedStorage`
- [[Boxing Simulator/Scripts/StudBackground|StudBackground]] — ModuleScript, `ReplicatedStorage`
- [[Boxing Simulator/Scripts/AreaBanner|AreaBanner]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/EnemyManager|EnemyManager]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/EnemyClient|EnemyClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/CombatHUD|CombatHUD]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/AreaConfig|AreaConfig]] — ModuleScript, `ReplicatedStorage`
- [[Boxing Simulator/Scripts/RebirthClient|RebirthClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/RebirthConfig|RebirthConfig]] — ModuleScript, `ReplicatedStorage`
- [[Boxing Simulator/Scripts/PetFollowClient|PetFollowClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/EggStandFX|EggStandFX]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/GiveBoxingGloves|GiveBoxingGloves]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/PunchRelay|PunchRelay]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/AreaPurchases|AreaPurchases]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/EggHatching|EggHatching]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/DevTools|DevTools]] — Script (server), `ServerScriptService`
- [[Boxing Simulator/Scripts/PunchInput|PunchInput]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/AreaGateClient|AreaGateClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/EggPanelClient|EggPanelClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/EggHatchClient|EggHatchClient]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/DevPanel|DevPanel]] — LocalScript, `StarterPlayerScripts`
- [[Boxing Simulator/Scripts/PunchAnimator|PunchAnimator]] — ModuleScript, `ReplicatedStorage`
- [[Boxing Simulator/Scripts/EggConfig|EggConfig]] — ModuleScript, `ReplicatedStorage.PetSystem`
- [[Boxing Simulator/Scripts/PunchCounterScript|PunchCounterScript]] — LocalScript, `StarterGui.PunchCounter`

## Added 2026-12-07
- `GloveConfig`, `DailyConfig` (ModuleScripts, ReplicatedStorage) · `GloveAction`, `DailyClaim` (RemoteFunctions)
- `GloveShop`, `DailyRewards`, `Leaderboards`, `Purchases` (Scripts, ServerScriptService)
- `GloveShopClient`, `DailyRewardsClient` (LocalScripts) · `RebirthClient` rewritten
- New attributes: `GlovesOwned`, `EquippedGlove`, `DailyStreak`, `LastDailyDay`, `BoostPunchesUntil`, `BoostGemsUntil`, `RobuxSpent` (all saved)
- Workspace: `GloveShop`, `Leaderboards`, `GroundPattern.SpawnCorner`

## ServerScriptService (server)
| Script | What it does | Note |
|---|---|---|
| `GiveBoxingGloves` | Puts gloves on every character when it spawns | [[Boxing Simulator/Systems/Punching & Gloves|Punching & Gloves]] |
| `PunchRelay` | Counts punches (+PunchMultiplier, rate-limited), relays punches to other players | [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]] |
| `AreaPurchases` | Handles buying Area 1 | [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] |
| `EggHatching` | Opens eggs: distance + cost check, rolls pets, stores them | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |
| `PetInventory` | Equip (max 3) / unequip / equip best / delete pets; sets `EquippedPets` + `PunchMultiplier` | [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]] |
| `Rebirths` | Rebirth requests, `Rebirths`/`RebirthMultiplier`, leaderstats | [[Boxing Simulator/Systems/Rebirths|Rebirths]] |
| `PlayerData` | Loads/saves each player's progress (DataStore) | [[Boxing Simulator/Systems/Saving|Saving]] |
| `AreaGuard` | Moves players out of areas they haven't bought | [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] |
| `StatUpgrades` | Buys stat levels with Gems, sets walk speed | [[Boxing Simulator/Systems/Stats|Stats]] |
| `DevTools` | Dev-only punch adding + give / clear pets | [[Boxing Simulator/Systems/Dev Panel|Dev Panel]] |

## StarterPlayer › StarterPlayerScripts (each player's client)
| Script | What it does |
|---|---|
| `PunchInput` | Click/tap → punch combo, +1 popup |
| `AreaGateClient` | Clickable Buy button on the gate, opens gate for the buyer |
| `EggPanelClient` | Egg pads + OPEN 1 / OPEN 3 panel |
| `EggHatchClient` | Hatch animation, "Need X more punches!" |
| `DevPanel` | DEV button + panel |
| `PetsInventoryClient` | Paw button + Pets page (equip, Equip Best, detail view, Delete) |
| `PetFollowClient` | Shows every player's equipped pets following them |
| `EggStandFX` | Eggs bob / sway / spin on the stands |
| `RebirthClient` | Rebirth button + panel + celebration |
| `StatsClient` | Stats button + page (T) |
| `AreaBanner` | "AREA N / Name" banner on entering an area |

## StarterGui
| Item | What it is |
|---|---|
| `PunchCounter` (ScreenGui) + `PunchCounterScript` | Middle-right punch counter |

## ReplicatedStorage
| Item | Type | Used by |
|---|---|---|
| `PunchAnimator` | ModuleScript | PunchInput (animation) |
| `RebirthConfig` | ModuleScript | Rebirth costs/boost, `PunchGain` |
| `RebirthRequest` | RemoteFunction | RebirthClient → Rebirths |
| `EnemyReward` | RemoteEvent | EnemyManager → CombatHUD |
| `PlayerPunched` | BindableEvent (ServerStorage) | PunchRelay → EnemyManager |
| `AreaConfig` | ModuleScript | Areas, enemy stats, gate prices |
| `StatsConfig` | ModuleScript | Stat list, costs, bonuses |
| `UpgradeStat` | RemoteFunction | StatsClient → StatUpgrades |
| `StudBackground` | ModuleScript | Stud grid behind menu buttons |
| `RestorePets` | BindableEvent (ServerStorage) | PlayerData → PetInventory |
| `Enemies` | Folder of models | 20 Blender enemy models |
| `PunchRemote` | RemoteEvent | PunchInput ↔ PunchRelay |
| `BuyArea` | RemoteFunction | AreaGateClient → AreaPurchases |
| `DevAddPunches` | RemoteEvent | DevPanel → DevTools |
| `DevGivePet` | RemoteEvent | DevPanel → DevTools (give / clear pets) |
| `PetSystem/EggConfig` | ModuleScript | All egg/pet settings |
| `PetSystem/HatchRequest` | RemoteEvent | EggPanelClient → EggHatching |
| `PetSystem/HatchResult` | RemoteEvent | EggHatching → EggHatchClient |
| `PetSystem/PetAction` | RemoteFunction | PetsInventoryClient → PetInventory |
| `PetSystem/Pets` | Folder of models | 16 Blender MeshPart pets: Dog, Cat, Fox, Turtle, Penguin, Seal, Polar Bear, Ice Dragon, Bat, Owl, Unicorn, Kitsune, Kangaroo, Gorilla, Lion, Phoenix |
| `PetSystem/Eggs` | Folder of models | Basic, Frost, Mystic, Champion (hatch-animation eggs) |
| `PetSystem/GloveIcon` | Frame | Glove picture reused in UIs |

## Player attributes (set by the server)
| Attribute | Meaning |
|---|---|
| `Punches` | Currency amount |
| `PunchMultiplier` | punches per click = sum of equipped pets' boosts (1 if none) |
| `EquippedPets` | JSON list of equipped pet names, max 3 |
| `Discovered` | JSON list of every pet type ever owned (Pet Dex) |
| `Area1Unlocked` | true once Area 1 is bought |
| `IsDev` | true if allowed to use the Dev Panel |
| `Rebirths` | number of rebirths |
| `Gems` | gem currency (from enemies) |
| `BossesBeaten` | highest area whose boss you've beaten (0–10) |
| `Area<N>Unlocked` | bought gate N |
| `RebirthMultiplier` | punch boost from rebirths (1, 1.5, 2, …) |
| `Stat_<Id>` | stat level: Stat_Strength, Stat_Health, Stat_Speed, Stat_PunchPower, Stat_GemFinder |
| `DataLoaded` / `DataError` | save loaded / why saving is off |
Plus a `leaderstats` folder (Punches, Rebirths) and a `Pets` folder on each player (IntValue per pet = how many they own).

## Workspace (main objects)
`GroundPattern` (floor) · `BoundaryWalls` (Cliffs + Decorations) · `Incubators` (egg stands) · `ClientPets` (made on each client for following pets) · `Area1Gate`…`Area10Gate` · `GateRidges` (land walls at each gate) · `Areas` · `Enemies` · `EnemySpawns` · `SkyBox` · `BoxingRings` (empty) · `SizeReferenceDummy` · `Baseplate` (hidden)
