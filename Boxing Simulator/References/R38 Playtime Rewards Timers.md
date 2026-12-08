---
tags: [boxing-sim, reference]
added: 2026-12-07
---
# R38 Playtime Rewards Timers
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/Reference Template|Reference Template]]

![[Boxing Simulator/References/R38 Playtime Rewards Timers.png]]

**Type:** image (UI) · **Sent:** 2026-12-07 · **Request:** "review these photos and only add the new ones to the reference photos fold..." (14 sent; 5 were repeats of R20–R24, 9 new: R33–R41)

## What's in it
A **Playtime Rewards** page with 10 cards, each showing a live mm:ss timer and the reward icon, plus a **Resets in** countdown.

## How it would work in Roblox
- Client timers are only for display. The server holds `PlaySeconds` and is the one that decides.
- "Resets in" = seconds until the next UTC midnight.

## Research
Couldn't identify the exact game from the screenshot. This is a common simulator UI pattern (see R12, R19).

## Takeaways for Boxing Simulator
- Built: the cards show timers that count down live, CLAIM! when ready, and RESETS IN in the header.

## Related
- [[Boxing Simulator/Systems/Daily Rewards|Daily Rewards]]
