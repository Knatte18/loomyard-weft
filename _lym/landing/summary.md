# Skip dobby probe passes during llm driver steps and for quiet halts

A probe tick started a continue pass, a chain of three processes, for every run at Run-Shed
except one whose child ran under a held Go driver lock.
Two more states that a pass could not act on now skip it:

- **A running child inside an llm driver's step.**
  `childDriving` now accepts a held run lock as well as a held Go driver lock.
- **A blocked or failed child with a quiet halt.**
  The new `battenshed.HaltQuiet` reads, without starting a process, the records the Run-Shed row keeps.
  A halt is quiet when a pass has seen it, its driver revive is spent, its notices are sent or dropped,
  no other machine owns the run, no owner check is due, and its binary re-step is off or not yet due.
  The dobby reads this as `RunView.ChildHaltQuiet`.

Both skips also require that no parent lock record names the run and that the `batten-watched` marker is in step.
A status write or another trigger still gives the pass, and so does a probe tick once a quiet halt's re-step is due.

## Design decisions

- `Shed.Run` and `Shed.Step` now wait up to `lock.ProbeGrace` for the run lock instead of trying once,
  so the dobby's lock probe does not make them report a busy shed.
- The revived marker now also records `none`, for a halt whose child had no driver strand.
  A `none` marker does not count as an attempt: a pass that later finds a dead strand still revives it.
- A halted child whose driver strand was live when a pass first saw the halt has an unspent revive
  and keeps its probe passes, so the pass still catches that strand's death and revives it once.
  A probe tick alone no longer revives a strand that appears after a `none` revived marker:
  it is revived at the next status write or due re-step, or at a pass another trigger gives, such as a lifted pause.
  A hand-back halt has no due re-step.
- The Run-Shed row's memory record gains `restep.off`,
  set for a blocked or failed halt that the binary re-step never acts on.

## To check by hand

- `childDriving` in `internal/battencli/dobbyreads.go` reads an llm driver only through the run lock a step holds.
  A live llm driver between two steps therefore reads as not driving and keeps its probe passes;
  check that this limit is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
