# Skip probe passes for llm-driven running and quiet halted children

The dobby gave no probe-tick pass to a run whose child was running under its held Go driver lock.
Two other unchanged states still got a continue pass on every probe interval, though such a pass only finds nothing to do and still starts the pass's step loop processes.
This change skips them as well.

## What changes

- **A running child under an llm driver.**
  `RunView.ChildDriving` (`internal/dobbyengine/passes.go`) now also holds when the child's run lock is held, beside its Go driver lock.
  A step of an llm driver holds the run lock, and a pass already counts that lock as a driver at work.
  `childDriving` in `internal/battencli/dobbyreads.go` reads both locks without a process.
- **A blocked or failed child whose halt is quiet.**
  The new `RunView.ChildHaltQuiet` gives a halted run no pass from a probe tick alone.
  It is read through the new `battenshed.HaltQuiet` (`internal/battenshed/innerrun_haltquiet.go`).
  That reader uses only the files the Run-Shed row keeps for the child: its memory record, the halt-warned, revived and notice-episode markers.
  It reads true when all of these hold:
  - a pass saw this halt;
  - no other machine stands as the run's owner, and no owner check is due;
  - the halt's revive is spent;
  - the halt's state-changed notice went or was dropped, and so did its driver-dead notice after a failed revive;
  - the halt's binary re-step is off, or its next check is due after now.
- Both readings still need no parent lock record naming the run and the batten-watched marker in step, through the shared `passWatchesNothing`.
  A read that fails keeps the run's probe passes, with one Warn per failure episode.
- A child status write, a batten status write, a lift, a start or an owed full pass still gives the pass it gave before.
  The run keeps the loop waking at the probe interval, so the probe tick after its re-step falls due gives the pass.

To make the halt readable from files, the Run-Shed row now records two facts it did not record before:

- The revived marker is also written, with the result `none`, when the halted child has no driver strand to revive.
  So the Go-driven halt, the template default, reads as spent.
  A strand found dead after a `none` marker is still revived once.
- The binary re-step records a blocked or failed halt it never acts on as off under its stop key: the re-step is unwired, or the halt is a hand-back halt.
  The memory record carries this as `restep.off`.

## Design decisions

- The skip stays conservative: any doubt about the child, its locks, its record, the parent lock records or the marker keeps the pass.
- Between two steps of an llm driver its run lock is free, so the child then reads as not driving and keeps its probe passes.
  No process-free reading tells a live llm driver strand from a dead one: liveness of a pane needs the multiplexer.
- A halted child whose driver strand is live has an unspent revive and keeps its probe passes.
  The pass must still catch that strand's death and revive it once.
- A quiet halt turns due again when its binary re-step check falls due.
  That interval starts at the notice probe and doubles up to 30 minutes, so a long quiet halt gets a pass at about that interval.
- An awaiting child is not covered.
  A paused child already gets no pass, since the run reads paused.

## To check by hand

- No before and after figure of process starts or CPU seconds per hour was measured.
  The change is not shown to cut the load; measure it on a machine with llm-driven and halted runs in flight.
- `TestPlanPass` pins the planning rows, and `TestHaltQuiet_ReadsWhetherAHaltsPassHasWorkBeforeItsReStep` pins the halt reading over real passes.
  The new `stepping` row in `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` pins the run-lock reading.
  No test runs a dobby over a quiet halt across several probe ticks and counts the passes it gives.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
