---
tags: [boxing-sim, combat]
---
# Punching & Gloves
Back to [[Boxing Simulator/00 Start Here|00 Start Here]] · Template: [[_Templates/System Template|System Template]]

**Status:** ✅ Working (R15). No hit detection yet.

## Boxing gloves
- Script: `ServerScriptService.GiveBoxingGloves`
- Every time a character spawns, a **red cartoon glove** is welded to each hand: red fist ball `RGB(225, 35, 40)`, darker thumb `RGB(185, 20, 30)`, white cuff.
- Gloves are **massless, no collision, no touch/query** — they never affect movement.
- Works for **R15 and R6**.
- **Size:** change `SCALE = 0.8` at the top of the script (1 = original size).

## Punch combo
- **Left click** (or **tap** on mobile) throws the next punch: **left jab → right cross → left hook**, then loops.
- **Cooldown:** 0.28 s between punches. Stop clicking for **1 s** and the combo restarts at the jab.
- The non-punching arm comes up to **guard** the face.
- Other players see your punches (relayed by the server).

### How the animation works (technical)
- Module: `ReplicatedStorage.PunchAnimator`
- Punches are **procedural** (no uploaded animation assets). Every frame in `RunService.PreSimulation` (after Roblox's Animator runs) the script adjusts each joint's `Transform`.
- **Arms** are *blended to replace* the walk/run swing during a punch → punches look the same standing or sprinting. **Waist** twist is *added on top* so the body keeps running naturally.
- Timeline per punch: wind-up 0.07 s → strike 0.07 s → hold 0.06 s → recover 0.18 s.
- Works on both old `Motor6D` joints and the new `AnimationConstraint` joints (see [[Boxing Simulator/Scripts/Roblox Studio Gotchas|Roblox Studio Gotchas]]).
- **R15 only** — R6 avatars won't animate.

### Scripts involved
| Script | Where | Job |
|---|---|---|
| `PunchInput` | StarterPlayerScripts | Reads clicks/taps, combo + cooldown, plays animation locally, shows **+1 popup**, tells server |
| `PunchAnimator` | ReplicatedStorage | The combo poses and per-frame animation |
| `PunchRemote` | ReplicatedStorage (RemoteEvent) | Client → server punch, server → other clients |
| `PunchRelay` | ServerScriptService | Rate-limits (0.15 s), adds +1 to Punches, relays to other players |

## +N popup
- Each punch shows a white **"+N"** (N = your pet multiplier: +1, +2, +3, +4.5) (dark navy outline) next to the **glove icon** from the gate sign.
- Pops in, floats up, fades out (< 1 s), at a slightly random spot near screen centre. Only the puncher sees it.

## Not done yet
- Punches **don't hit anything** — no hit detection on players, bags or dummies.
- No punch sound effects.
See [[Boxing Simulator/00 Start Here#What's next ⏭️|What's next]].

## Related references
- _none yet_

## Bugs
See [[Boxing Simulator/Bugs|Bugs]].

## My notes
- 
