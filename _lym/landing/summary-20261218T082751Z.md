# Give no probe-tick pass to a run whose child is driving

On every probe tick the dobby started a continue pass, `batten run <slug> --continue-pass`, for every running run at Run-Shed.
Each pass is a chain of three processes: the pass, its `batten step --until-stop` and a detached loop child.
With about ten runs in flight that came to some thirty short-lived processes a wave, all starting in the same second,
though most of those passes found the child still at work and yielded.

## What changes

- `dobbyengine.RunView` gains `ChildDriving`:
  the run's child status reads running, the child's Go driver lock is held, and no parent lock record names the child's run.
  The listing (`battencli.DobbyRunsOf`) reads it for a run in the `running` FSM state only,
  from the child record it already judges, one lock probe and one read of the parent lock records.
- `planPass` gives no continue pass to such a run when the probe tick is its only trigger.
  A child or batten status write, a dobby start, a pause lift, an exit that moved the run on, or an owed full pass still gives the pass it gave before.
- A run whose child drives still marks the dobby busy, so the loop keeps waking at the probe interval;
  the run notices, stall watch and gate-hold checks that ride on probe ticks keep their cadence.
- The running arm's wait reason in Run-Shed now says the dobby re-checks the child on each status write,
  and on each probe while no driver holds it.

## Design decisions

- The skip covers only a running child under a live driver.
  The Run-Shed check does real work on a probe pass in the other cases:
  it respawns a running child whose driver died, revives a halted or awaiting child's dead driver,
  acts on a decision written for an awaiting child, and finishes a done child once its driver ends.
  None of those writes the child's status file first, so each still needs the probe pass.
- A parent lock record naming the child keeps the probe passes, since Run-Shed's idle watch releases that lock
  only on a probe pass, once every agent of its owner has idled for the bound.
- A parked run is left as it was, since its resume goes through its own pass.
- No before-and-after figures of process starts or CPU per hour are given.
  The figure needs the dobby of a deployed build running about ten runs, which a branch cannot show.

## Tests

- `TestPlanPass` gains rows: a probe tick alone gives none to a run whose child drives,
  while a child write and a batten write give a continue pass and an owed full pass stays full.
- `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` reads `ChildDriving` for a running run under its child's driver lock,
  not for a parked one, and not for one a parent lock record names.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
