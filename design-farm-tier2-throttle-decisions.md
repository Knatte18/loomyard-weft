# Decide whether the farm tier2 after figure needs more runs

`farm-tier2-throttle-decisions` · Note · feature

Depends on: [`farm-tier2-after-throttle`](design-farm-tier2-after-throttle.md)

The study docs/research/farm-tier2-after-throttle.md sets whole-tree tier2 runs on Septim before, under and after the -p=2 throttle.

Findings that ask for a decision:

- -p explains the whole rise from 88 s to 203 s of median wall; load from other runs adds about 17 s under -p=16. Whether to keep -p=2 off the farm for good, or throttle another way (see farm-throttle-switch), is the operator's call.
- Only one run reached the after set (87 s, empty queue), as the hub was idle past the six-hour limit. Decide whether two more whole-tree farm runs are worth reading before the figure is trusted.
- Raising WSL2 to 16 processors left the farm at -p=16, as before, so the larger VM shows no gain in tier2 wall.
- Every placement record names slots: 3 for the farm queue, also under the one-slot throttle, so the records do not show farm.slots. Decide whether the placement record should carry the farm's effective slots.