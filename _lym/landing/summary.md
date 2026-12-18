# Give no probe-tick pass to a run whose child is driving

On every probe tick the dobby started a continue pass, `batten run <slug> --continue-pass`, for every running run at Run-Shed.
Each pass is a chain of three processes: the pass, its `batten step --until-stop` and a detached loop child.
With about ten runs in flight that came to some thirty short-lived processes a wave, all starting in the same second,
though most of those passes found the child still at work and yielded.

## What changes

- `dobbyengine.RunView` gains `ChildDriving`.
  It is set when the run's child status reads running, the child's Go driver lock is held,
  and no parent lock record names the child's run.
  The listing (`battencli.DobbyRunsOf`) reads it for a run in the `running` FSM state only.
  It uses the child record it already judges, one lock probe and one read of the parent lock records.
- `planPass` gives no continue pass to such a run when the probe tick is its only trigger.
  A child or batten status write, a dobby start, a pause lift, an exit that moved the run on, or an owed full pass still gives the pass it gave before.
- A run whose child drives still marks the dobby busy, so the loop keeps waking at the probe interval.
  The run notices, stall watch and other checks that ride on probe ticks keep their cadence.
- In Run-Shed, the running arm's wait reason now says the dobby re-checks the child on each status write,
  and on each probe while no driver holds it.

## Design decisions

- The skip covers only a running child under a live driver.
  In every other case, the Run-Shed check does real work on a probe pass:
  it respawns a running child whose driver died, revives a halted or awaiting child's dead driver,
  acts on a decision written for an awaiting child, and finishes a done child once its driver ends.
  None of those writes the child's status file first, so each still needs the probe pass.
- A run whose child is named by a parent lock record keeps its probe passes.
  Run-Shed's idle watch releases that lock only on a probe pass, once every agent of its owner has idled for the bound.
- A parked run is left as it was, since its resume goes through its own pass.
- No before-and-after figures of process starts or CPU per hour are given.
  They need the dobby of a deployed build running about ten runs, which a branch cannot show.

## Tests

- `TestPlanPass` gains rows: a probe tick alone gives no pass to a run whose child drives,
  a child write or a batten write still gives a continue pass, and an owed full pass stays full.
- `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` reads `ChildDriving` as true for a running run under its child's driver lock.
  It reads it as false for a parked run and for one a parent lock record names.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
