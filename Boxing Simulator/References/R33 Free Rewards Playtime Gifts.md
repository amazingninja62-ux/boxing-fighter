---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R33 Free Rewards Playtime Gifts
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R33 Free Rewards Playtime Gifts.png]]

**Type:** image (UI) · **Sent:** 2026-12-07 · **Request:** "review these photos and only add the new ones to the reference photos fold..." (14 sent; 5 were repeats of R20–R24, 9 new: R33–R41)

## What's in it
A **Free Rewards** panel with a grid of 12 gift boxes. Each has a countdown (minutes of play) and turns into a claimable gift when it reaches zero. The rewards are a mix of currency, potions and a pet.

## How it would work in Roblox
- Count each player's seconds played (server loop, 1 s) and store it as an attribute.
- The config is a list of `{Minutes, Reward}` entries. The server checks the time before it pays out, so the client can't claim early.
- Reset the list every day (UTC) so players come back.

## Research
Couldn't identify the exact game from the screenshot. This is a common simulator UI pattern (see R12, R19).

## Takeaways for Boxing Simulator
- Built as the **Playtime** tab inside Rewards: 10 gifts at 1–60 minutes, plus a big bundle at 60 minutes.

## Related
- [[Boxing Simulator/Systems/Daily Rewards|Daily Rewards]]
