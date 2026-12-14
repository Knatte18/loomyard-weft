# Decide whether the farm tier2 after figure needs more runs

`farm-tier2-throttle-decisions` · Note · feature

The study docs/research/farm-tier2-after-throttle.md sets whole-tree tier2 runs on Septim before, under and after the -p=2 throttle.

Findings that ask for a decision:

- -p explains the whole rise from 88 s to 203 s of median wall; load from other runs adds about 17 s under -p=16. The hand-set config throttle is gone, and since a7cb7aaf9 `lym gate farm throttle on [--for <duration>]` holds a farm machine at one slot and -p=2 and ends by itself. Whether that throttle should keep -p=2, or hold the farm back another way, is the operator's call.
- Only one run reached the after set (87 s, empty queue), as the hub was idle past the six-hour limit. Decide whether two more whole-tree farm runs are worth reading before the figure is trusted.
- Raising WSL2 to 16 processors left the farm at -p=16, as before, so the larger VM shows no gain in tier2 wall.
- Every placement record the study read names slots: 3 for the farm queue, also under the one-slot throttle. Since a7cb7aaf9 a run placed under a throttle records `throttled_until`, but the record still does not show the farm's effective slots. Decide whether it should.
