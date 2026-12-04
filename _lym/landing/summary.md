# Machine choice counts only the last day's runs toward a run time

`gateslot.ChooseMachine` sent every whole Finalize tier2 run to this machine, though the farm now runs one in about 100 s against about 350 s here.

## Cause

The chooser takes a host's run time for a tier and gate key from that host's own runs of both, when it has at least three.
The farm's only Finalize tier2 runs came from two days earlier, on a slower setup: 458 s, 456 s and 1241 s.
Every weighing in the run log from that morning before 08:52 compared a farm figure of 458 s against 331–356 s here, so it picked this machine.
Since the run then never went to the farm, no newer run replaced the stale figure.
It would have held until the run log's 14-day retention dropped those three records.

The farm's recent tier2 runs under other gate keys took about 7 s.
They did not count, because the runs of the run's own gate key come first.

## Change

- `historyMaxAge` (24 h) bounds the run history: a run that started more than a day before the weighing counts toward no run time.
  A host whose runs of the key are all older falls back to its recent runs of the tier, then to the other host's figure, as before.
- The `TestChooseMachine` row `RunsStartedOverADayAgoCountAsNone` replays the case.
  The farm has three runs of the key at 458 s from two days back and three recent runs of another key at 7 s, and this machine has three runs at 350 s.
  Before the fix the chooser picks this machine, and after it the farm.
  The table's other records now start an hour before the weighing, so the bound leaves them counted.
- The package doc of `internal/gateslot` states the bound.

## Design decisions

- No record holds a weighing of a whole Finalize tier2 run, since placements were first recorded only after tier2 runs had been held on this machine by config.
  So the cause comes from the code and from rebuilding each such run's figures out of the run records written before that hold.
- An age bound was chosen over a rule that weighs each host's key runs against its newer runs of the tier.
  It fixes the lock-out with one constant, and a day still covers many runs of every busy key.
  A hub idle for over a day weighs both machines as having no runs, which the chooser already treats as equal, so the run goes to the farm.

## Merge danger

**Door:** two-way
**Blast radius:** gate
