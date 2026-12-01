# Narrow Finalize's batch wait and time landing waits in the report

Finalize's batch wait now waits only for runs that are close to arriving,
each landing wait is recorded with the run, and `lym report timing` stops counting finished runs as in flight.
The background is the Finalize time study in `docs/research/speed/finalize-time-2026-12-01/report.md`.

## What changes

**Batch wait.**
Another run is waited for only when its current row lies after its recipe's last review row.
A run at a review row or earlier is never waited for, whatever its estimated arrival.
The estimate and the overdue rule still apply to the runs that remain.
A review row can end in seconds or after several fix rounds,
so its median says nothing about how far one run in it has come.

**Landing wait record.**
Finalize writes each wait to `landing-waits.json` in the run's tracked records directory, so it outlives the worktree.
There are three kinds:

- `landing_batch`: the batch wait before the parent lock.
- `lock_queue`: a stretch of the lock wait where the lock is free but another run's turn comes first.
- `parent_lock`: a stretch of the lock wait where another run holds the lock.

**Timing report.**

- The three kinds appear as wait kinds, and they come out of a run's active time.
  A run without the record shows none of them.
- A pair records branch that has no archive tag at its tip and whose shed state is done gets the new run state `finished`,
  whether or not its pair is live.
  Its span ends at its own last stamp instead of running to the snapshot, and it enters no phase median.
- Such a branch with no live pair was previously left out as abandoned; it is now reported.

## Design decisions

- "Review row" means any row of a segment that holds a Bouncer row, read from the expanded recipe
  (`loomrecipe.LastReviewRow`).
  In a recipe with no such segment, every row counts as past it.
- Time queued behind the run that holds the lock counts as `parent_lock`;
  `lock_queue` covers only the stretches where nobody holds it.
- A wait is written when it ends, so one cut off by a killed process is not recorded.
  A batch wait that never slept leaves no entry.
- A failed write of the record is logged and does not affect the landing.
- The new package `internal/landingwait` is the record's one writer and one parser.
  It is added to the import allowlists of `landingshed` and `reportengine`.
- The report turns a record that does not decode, or a wait of an unknown kind, into a finding and does not count it.
- The default of `landing.batch_wait_min` is unchanged.

## To check by hand

- Check that only a batch wait that slept is recorded
  (`internal/landingshed/finalize_gather.go`, `gatherBatch`).
  The `NoRecordWhenNothingIsDueUnderAMovingClock` case of `TestGatherBatch` covers it.
- Check the read of the landing wait record at a pair records branch tip
  (`internal/reportengine/timing.go`, `selectPairRuns`).
  A `TestComputeTiming` case with the record on such a branch covers it.

## Merge danger

**Door:** two-way
**Blast radius:** landing

A revert leaves the `landing-waits.json` files already written in records branches, where nothing reads them.
