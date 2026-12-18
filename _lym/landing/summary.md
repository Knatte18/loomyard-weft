# The dobby gives no probe pass to a run whose child is driving

The dobby gave every run in flight a `lym batten run <slug> --continue-pass` on each probe tick, about every 30 seconds.
Each pass starts `lym batten step ... --until-stop` and a `--loop-detached` child,
so ten runs meant about 30 lym processes starting in the same second, each spending 1 to 3 seconds of CPU.
For a run whose child is already at work, such a pass only finds the child still working.

## What changes

A probe tick alone no longer gives a continue pass to a run whose child drives.
The run's next pass waits for a status write (batten's or the child's), a start, a lift, an advance, or an owed full pass.
The run still keeps the loop waking at the probe interval, so its notices and stall watch run on each probe tick as before.

`RunView.ChildDriving` (`internal/dobbyengine/passes.go`) is true when all of these hold:

- the run is running and the child's status reads running;
- the child's Go driver lock is held;
- no parent lock record names the run;
- the run's batten-watched marker is as a pass would leave it.

`planPass` returns no pass for such a run on a probe tick alone.
A full pass owed, a lift, a producer other than Run-Shed, a child status write and a batten status write still give the pass they gave before.

`dobbyRunViews` in `internal/battencli/dobbyreads.go` fills the field through `childDriving`.
A parent lock record that names the run keeps its pass, since that pass watches the lock for idleness.
A marker out of step keeps its pass too, since the pass rewrites it and the child's driver reads it at every stop.
`battenWatchedInStep` in `internal/battencli/notices.go` judges the marker.
It judges the parent orch from files alone, through the new `orchcli.ParentOrchHeld`,
and reads as out of step when files cannot settle that destination.
`orchroute.HoldsStrand` is the former `holdsOrchStrand`, exported for it.

A read that fails leaves the child not driving, so the run keeps its probe passes, with one Warn per failure episode and slug.

## Design decisions

- The skip is conservative: any doubt about the child, its lock, the parent lock records or the marker keeps the pass.
- The skip covers the running child under a held Go driver lock, the template default driver.
  Children driven by an llm, and halted children whose spent state is unchanged, still get their probe passes.

## To check by hand

- No before and after figure of lym process starts or CPU seconds per hour with ten runs in flight was measured.
  The change is not shown to cut the load; measure it on a machine with runs in flight.
- Only the running child under a held Go driver lock skips its probe pass;
  the llm-driven running child and the spent halted child keep theirs.
- The unit cases in `TestPlanPass` and the reading cases in `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` pin the planning and the reads.
  No test runs a dobby over a driving child across several probe ticks and counts the passes it spawns.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
