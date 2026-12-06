# A cancelled run holds no beam.max_runs place and owes no pass

A cancel that keeps its pair leaves the run's batten record in state `cancelled`.
The dobby filtered only state `done` out of the runs it drives, so a kept-pair cancelled run stayed among them:
it took a `beam.max_runs` slot, counted toward the plan-ahead bound and toward `beam.hub_max_runs` in other dobbies' hub counts,
kept the full pass a dobby start owes every listed run, and `lym beam status` drew it as `running` with `full pass owed`.
A third released task beside two live runs and one such cancelled run waited on `beam.max_runs 3` and never started.

## What changes

- `internal/dobbyengine`: a new `drivenNoFurther` reads batten state `done` or `cancelled`.
  It replaces the done-only checks in the pass driver's run filter, the heartbeat, `runGoing` and `countsAhead`.
  A cancelled run is therefore owed no pass, takes no slot, does not count ahead of its dependencies, and its state entry is dropped, its owed full pass with it.
  The leftover teardown and the kept-pair notice still read the full listing, so a kept pair is neither torn down nor forgotten.
- `BuildView` lists only runs that are neither done nor cancelled, and a cancelled run takes no slot there.
  It now collects the kept pairs from every listed run before that filter, so `lym beam status` still shows `kept pair, cancelled … ago; way forward: lym fabric remove <slug>`.
- `internal/battencli`'s `HubSlots` leaves a run in state `cancelled` out of the hub count.
- The package docs of `dobbyengine` state the rule.

## Design decisions

- The rule reads batten's own state `cancelled`, as the existing rule reads `done`.
  The finished cancel writes that state together with the cancel finish.
  Reading it directly also covers a cancelled record whose task branch is gone from origin, which the run state machine reads as no record at all.
- A cancel still under way, with its intent written and no finish yet, keeps its slot as before: the run is not cancelled until the cancel finishes.

## Tests

- `TestBuildView` gains a row: with `beam.max_runs: 1`, a kept-pair cancelled run is not listed, leaves the slot free for a ready task, and shows as a kept pair.
- `TestStartReady_RefusalsAndBackoff`'s done-run case now also holds a kept-pair cancelled run that owes a full pass.
  With `beam.max_runs: 1` the ready task starts, no pass goes to the cancelled run and its state entry is dropped.
- `TestHubSlots` gains a row: another dobby's cancelled run with its pair kept is left out of the hub count.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
