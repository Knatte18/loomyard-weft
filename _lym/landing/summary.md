# Let a cancelled run with a kept pair hold no beam.max_runs place

A run cancelled with `lym batten cancel <slug>` and no `--remove` keeps its pair.
Until its pair was removed, the dobby still listed that run as `running` with a full pass owed, and counted it toward `beam.max_runs`.
A further released task then showed `waits on beam.max_runs` and did not start.
A cancelled run now holds no run place, is not listed among the dobby's runs, and is owed no pass, whether or not its pair is kept.

Closes #402

## What changes

- `dobbyengine` treats a cancelled run like a done one through the new `drivenNoFurther`.
  Such a run is dropped from the run list after the listing, so it is planned no pass and its state-record entry is removed.
  The heartbeat skips it, and it no longer counts as a run going or against the plan-ahead bound.
- `BuildView` leaves a cancelled run out of both the listed runs and the slot count.
  Its kept pair still shows under `Kept`, so `lym beam status` keeps the `kept pair, cancelled ...; way forward: lym fabric remove <slug>` line.
- `battencli.HubSlots` counts no run in state cancelled toward the hub's other runs.
- The `dobbyengine` package doc and the doc comments of the touched functions state the rule.

## Design decisions

- A cancelled run takes no slot whether or not its pair is kept, so the rule does not branch on `--remove`.
  A done run still takes a slot while its driver lock is held; a cancelled run takes none, since a cancel has finished by the time the state reads cancelled.
- In `BuildView` the kept pairs are collected from every listed run before the done and cancelled runs are filtered out, sorted by slug as the runs were.
  Kept-pair output is unchanged for existing cases.

## Tests

- `TestBuildView`: a cancelled run with a kept pair is not listed and takes no slot, its pair shows under `Kept`, and a ready task is not marked as waiting on `beam.max_runs`.
- The start-refusals test: a cancelled run with a kept pair takes no slot, gets no pass, and leaves the state record, as a done run does.
- `TestHubSlots`: a cancelled run with its pair kept is left out of the count.

## Check by hand

Not run against a live dobby: cancel a run without `--remove`, then check that `lym beam status` no longer lists it as running, and that a task waiting on `beam.max_runs` starts.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
