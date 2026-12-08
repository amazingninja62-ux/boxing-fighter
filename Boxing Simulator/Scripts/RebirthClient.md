---
tags: [boxing-sim, script]
---
# RebirthClient
Back to [[Boxing Simulator/Scripts/Scripts Index|Scripts Index]] · System: [[Boxing Simulator/Systems/Rebirths|Rebirths]] · Template: [[_Templates/Script Template|Script Template]]

| | |
|---|---|
| Type | LocalScript |
| Location in Studio | `StarterPlayerScripts` |
| System | [[Boxing Simulator/Systems/Rebirths|Rebirths]] |

## What it does
Pink **Rebirth** button (simple white circular-arrow icon drawn from a 48×48 table of colour runs, over a faint stud grid; tilted progress % top-right that turns green and pulses at 100%) under the Pets button; **B** toggles. Panel shows rebirths, boost now → next, cost with glove icon, progress bar, note, and REBIRTH button (click twice to confirm). On success the panel closes and a celebration plays (gold flash, REBIRTH! text, confetti).

## Settings you can change
- Panel size `W = 430`, `H = 340`
- Button position `UDim2.new(0, 14, 0.5, 36)`

## Talks to
`RebirthRequest` → [[Boxing Simulator/Scripts/Rebirths|Rebirths]]. Reads `Punches`, `Rebirths`.

## Notes
- The full code lives in Roblox Studio (open the script there).
-

- 2026-12-06: icon simplified; stud background; closes when the Stats page opens.
