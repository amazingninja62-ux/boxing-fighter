---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R32 Free Potions Panel
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R32 Free Potions Panel.png]]

**Type:** image (UI panel) · **Sent:** 2026-12-07 · **Request:** "add these ones aswell" (batch of 8, R25–R32)

## What's in it
**Free Potions!** panel (cyan stud header, gift icon, red X): three potions on a sunburst — **2x Heat**, **2x Trophies**, **2x Luck**. Requirements: 👍 **LIKE + FAVORITE** (yellow FAVORITE button) and **JOIN THE GROUP** (blue JOIN button), then a white **CLAIM** button.

## How it would work in Roblox
- Favorite prompt: `AvatarEditorService:PromptSetFavorite`. Group check: `Player:IsInGroup(groupId)` on the server.
- Potions = timed boosts (`BoostUntil` attributes), saved so they survive rejoining.
- Check Roblox's current rules before tying rewards to likes/favorites; a group-join reward is the common safe version.

## Research
Couldn't identify the exact game from this screenshot.

## Takeaways for Boxing Simulator
- **Potions** as a reward type: 2x Punches, 2x Gems, 2x Luck (10 min). A free one for joining the group is a nice first boost.

## Related
- [[Boxing Simulator/Systems/Stats|Stats]] · [[Boxing Simulator/Systems/Eggs & Pets|Eggs & Pets]]
