# Finalize waits briefly to gather a landing batch

Batched landing only helps when runs are queued together.
Runs that reach Finalize apart each take the parent lock alone and pay their own landing gate run,
and gate slots are the hub's bottleneck.

This change adds a bounded wait between a run's landing queue entry and the parent lock.
The run waits for other runs on the same parent that are at Finalize or estimated to reach it soon,
so they can land together under one gate run.
When every estimate lies past the window, it goes to the lock at once.

## Behaviour

- New key `landing.batch_wait_min` sets the window in minutes.
  The template default is `10`, so the wait is on unless a hub sets `0`.
  A value below 0 reads as 0 with one warning.
  It has the same config category as `landing.batch_max`.
- Only a first pass whose queue entry has no outcome waits.
  A pass back from a fixer, a landing known before the lock to need GitHub and a batch size of 1 do not.
  A need set only by GitHub's repository rules is not known then, so such a run queues and can wait.
- A run is waited for while it is on the same parent branch, is running, has no queue entry
  and is estimated to reach Finalize before the deadline.
- The wait ends once no run is due, the queue holds a full batch, a pause covers the run or the deadline passes.
  It also ends once the run's own entry is gone or has an outcome, as when another run's batch takes it.
- A failed read of the queue or the pause record ends the wait with a warning, and the run goes on to the lock.
  So does a failure to open the board or list its tasks while reading the in-flight runs.
  A single run whose records cannot be read is left out with a warning, and the wait goes on over the others.
- The wait never holds the parent lock.
- It polls every 5 seconds, doubling to 30 while the set of runs waited for is unchanged.

## The estimate

`timeToFinalize` sums the median visit time of each row from a run's current row up to Finalize,
less the time already spent in the current row, but never more than that row's median.
`rowMedians` takes those medians over the status histories of the in-flight runs on this machine.
A visit's length sums the span of each history entry's first call, so idle time between calls does not count.
`internal/loomcli/landinggather.go` reads the runs from the hub's task list, their origin records, recipes and status files.

## Design decisions

- **Overdue runs are dropped.** A run that entered its current row longer ago than that row's median plus the window
  is not waited for.
  Halts and pauses count in that time, because the history stamps no start for a call under way,
  so a resumed run can be missed.
- **A row with no timed visit counts as taking no time.**
  Rows a run skips get no timed visit, so treating them as unknown would suppress most estimates.
  An underestimate costs at most the window.
  With little history, this makes a sibling look closer to Finalize than it is.
- **A run at Finalize with no queue entry counts as arriving now,** since it joins after its lock-free merge.
  One known before the lock to need GitHub never joins, so it is waited for until it is overdue or the window ends.
  A run past Finalize is not waited for.
- **Only runs on this machine are read.**

## To check

- Check that `timeToFinalize` in `internal/landingshed/finalize_gather.go` covers a sibling at its Finalize row
  that has not joined the queue yet: it returns an estimate of 0 for one unless it is overdue.
  Such a sibling runs the owner checks, the lock-free merge and any conflict session before it joins.
- No test checks that the parent lock is free while the wait sleeps.
- No figures show how much gate time the wait saves, or what it adds to each landing and to dependent tasks.
  A batch whose gate fails also bisects, which costs more gate runs than landing alone.

## Merge danger

**Door:** two-way
**Blast radius:** landing
