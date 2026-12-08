---
tags: [boxing-sim, gloves]
---
# Glove Shop
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Inspired by [[Boxing Simulator/References/R30 Knife Upgrade Pads|R30]] / [[Boxing Simulator/References/R15 Hunter Power Stands|R15]]

**Status:** ✅ working (2026-12-07). Saved.

10 gloves on a stepped stud **stage** on the east side of the spawn (`Workspace.GloveShop`, `Stage`): front row Classic → Sunset, back (raised) row Frost → Champion. Walk up and press **E**: Buy (Punches) or Equip. Pads: red = locked, green = owned, gold = equipped. A yellow arrow floats over the next glove to buy. Your character's gloves take the colours of the equipped pair.

| Glove | Price | Punches | Damage |
|---|---|---|---|
| Classic | free | x1 | — |
| Sky | 500 | x1.25 | +10% |
| Lime | 2,500 | x1.5 | +20% |
| Royal | 10,000 | x2 | +35% |
| Sunset | 40,000 | x3 | +50% |
| Frost | 150,000 | x4.5 | +75% |
| Lava | 500,000 | x6.5 | +100% |
| Golden | 2,000,000 | x10 | +150% |
| Galaxy | 8,000,000 | x15 | +225% |
| Champion | 30,000,000 | x25 | +350% |

**Looks:** Blender glove model on every pedestal (`ReplicatedStorage.GloveModel`). Lava / Golden / Galaxy / Champion have particles + light (also on the player's gloves), spin and pulse; Champion cycles through rainbow colours.

Multiplies with pets, rebirths and stats (`RebirthConfig.PunchGain`, `AreaConfig.PlayerDamage`).
Scripts: `GloveConfig` (ReplicatedStorage), `GloveShop` (server, `GloveAction`), `GloveShopClient`; `GiveBoxingGloves` paints spawned gloves. Attributes `GlovesOwned` (JSON), `EquippedGlove`.
