# Finalize waits briefly to gather a landing batch

Batched landing only helps when runs reach Finalize together.
In practice runs arrive minutes apart, so each one takes the parent lock alone and pays a full landing gate run.
Gate slots are the bottleneck, and a landing gate run holds one for about 13 minutes.

This change adds a bounded wait before the parent lock.
After a run joins its parent's landing queue, and before it takes the lock, it waits for the other runs on the same parent that are about to reach Finalize too.
Those runs then sit in the queue when the lock's holder takes its batch, and they land together under one gate run.

## Behaviour

- New key `landing.batch_wait_min` (template default `10`, hub-wide, barred from the local layer like `landing.batch_max`).
  `0` keeps the old behaviour; a value below 0 reads as 0 with one warning.
- The wait runs only on a first pass whose queue entry has no outcome.
  A pass back from a fixer, a landing that needs GitHub and so writes no queue entry, and a batch size of 1 never wait.
- A run is waited for while it is on the same parent branch, is running, has no queue entry,
  and its estimated arrival at Finalize falls before the deadline (`batch_wait_min` after the wait began).
- When every estimate lies past the deadline, the run goes to the lock at once with no wait.
- The wait also ends once the queue holds a full batch, a pause covers the run or the deadline passes.
- The wait never holds the parent lock.
  The run's earlier lock-free merge may go stale meanwhile; the existing locked path merges the parent again before gating, as it always has.
- A failed read of the in-flight runs or the queue ends the wait with a warning, so a broken read never stops a landing.
- It polls from 5 seconds, doubling to 30 seconds while the set of runs waited for is unchanged.

## The estimate

`timeToFinalize` sums the median visit time of each row from the run's current row up to Finalize,
then takes off the time the run has already spent in its current row, but never more than that row's median.
`rowMedians` takes the medians over the status histories of every in-flight run on this machine.
A visit is a stretch of consecutive history entries of one row, from the first call's start to the last call's verdict.
A visit still under way, or one with no start stamp, is not counted.
`internal/loomcli/landinggather.go` reads those runs from the hub's task list, their origin records, recipes and status files.

## Design decisions

- **Default window of 10 minutes.** It is below the roughly 13 minutes one landing gate run holds a slot, so a wait that gathers one more run costs less slot time than that run's own gate run.
  `0` turns the feature off.
- **A row no visit has timed counts as taking no time.** Rows a recipe skips never get a timed visit, so treating an untimed row as unknown would stop the wait for almost every run.
  The cost of an underestimate is bounded by the window.
- **Runs at Finalize or past it are not waited for.** Such a run either has already joined the queue, or lands through a pull request and never joins, and waiting for it would always run out the window.
- **Only runs on this machine are read.** A batch can only take a run whose worktree is here, so a run owned elsewhere could never join.

## Tests

- `TestTimeToFinalize` and `TestRowMedians` pin the estimate and the median pooling.
- `TestGatherBatch` drives the wait with a fake clock and a real landing queue. It covers waiting until a due run joins, waiting out the window for one that never joins, and landing at once for each reason the wait ends early.
  `TestGatherBatch_Cancelled` covers cancellation.
- `TestConfig_BatchWait` and the template-defaults test pin the key.
- The `landingDeps` field guard now also walks `GatherDeps`.
- Not covered by a dedicated test: `gatherRuns` in `internal/loomcli`, the reader of the in-flight runs, which only composes existing record reads.

## Merge danger

**Door:** two-way
**Blast radius:** landing
