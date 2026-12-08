---
tags: [reference, ui, areas]
type: image (game screenshot)
source: unknown Roblox simulator ("Area 150")
date-added: 2026-12-02
---
# R04 Area Gate Sign
Back to [[Boxing Simulator/00 Start Here|00 Start Here]]

![[R04 Area Gate Sign.png]]

## What's in it
A glowing **cyan see-through wall** between blocky pillars, with a sign on it: **"Area 150"**, a **gold-bars icon + "15k"**, and a big **green "Buy" button**. Pets and players visible at the bottom.

## Breakdown — how it would work in Roblox
- **Mechanics:** pay currency → the wall disappears **for that player only**; everyone else still sees it.
- **UI:** a `SurfaceGui` on the wall: title, icon + price, Buy button. Rounded cartoon font (FredokaOne), thick dark outlines.
- **Layout:** gate fills the opening between two pillars.
- **Scripting ideas:**
  - Server checks price + subtracts (never trust the client).
  - Client makes the wall `Transparency = 1`, `CanCollide = false` locally after a successful buy.
  - Buttons on a part's SurfaceGui only work if the gui is in **PlayerGui** with `Adornee` set.
  - Save the unlock (DataStore) and re-apply it when the player joins.

## Research
- **Game:** not confirmed. The gold-bar currency icon and numbered areas look like *Pet Simulator 99*, where later areas cost **Gold Bars** (bars = compiled millions of coins). Sources: https://progameguides.com/roblox/how-to-get-gold-bars-in-pet-simulator-99-roblox/ · https://gamertweak.com/get-gold-bars-pet-simulator-99
- **How gates are usually built:** Roblox DevForum advice is to hide the gate **locally** (client sets transparency) and **store the unlock in a DataStore** so it stays gone for that player. Source: https://devforum.roblox.com/t/how-would-i-go-about-making-an-area-gate-like-in-simulators/2944641
- **Saving:** Roblox recommends one data store for player data with **one key per player** (all their data in one record), loaded into memory on join. Source: https://create.roblox.com/docs/cloud-services/data-stores/best-practices

## Takeaways for Boxing Simulator
- Per-player gates ✅ (done). **Saving the unlock is the missing piece** → [[Boxing Simulator/Bugs|Bugs]] B2.
- Price with an icon reads faster than a number alone.
- Later areas could use a "big" currency (like gold bars) once numbers get huge.

## What we built from it
Area 1 gate: dark see-through wall, "Area 1" + glove + "250" + green Buy, working purchase. → [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]]

## Related systems
- [[Boxing Simulator/Systems/Areas & Gates|Areas & Gates]] · [[Boxing Simulator/Systems/Punches (Currency)|Punches (Currency)]]
