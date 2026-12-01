# Finalize waits only for runs about to arrive, and records its waits

The Finalize time report of 2026-12-01 (`docs/research/speed/finalize-time-2026-12-01/report.md`) found the batch wait near half of Finalize's time,
found no record that splits a landed run's batch wait from its parent lock wait,
and found `lym report timing` running three finished runs to the snapshot as if still in flight.
This change fixes all three.

## Batch wait only for runs past their last review row

Finalize's batch wait estimated when another run reaches Finalize from one median per row, taken over every run in the hub.
A review row such as Code-Review can end in seconds or after several fix rounds,
so its median says nothing about how far one run in it has come.

The batch wait now leaves out every run at its recipe's last review row or before it, whatever its estimate.
It waits only for a run at a short mechanical row after it, such as Drift-Recheck, Describe, PR-Review or Finalize.
`loomrecipe.LastReviewRow` names that row: the last row, in expanded order, of a segment that holds a Bouncer row.
The reader of in-flight runs carries it on each `GatherRun`, and `pastLastReview` in `finalize_gather.go` applies it.

## Each landing wait in the run's records

Finalize appends each wait to a new landing wait record, `landing-waits.json`, in the run's tracked records directory, as the wait ends.
Each transition commit carries the record to the run's records, so it outlives the worktree.
A wait has a kind and its wall-clock bounds:

- `landing_batch`: the batch wait before the parent lock;
- `lock_queue`: a stretch of the parent lock wait in which the lock is free but another run's turn comes first;
- `parent_lock`: a stretch in which another run holds the lock.

The parent lock guard splits its wait at each change of holder.
It tells each stretch to Finalize, which records it.
The new package `internal/landingwait` holds the record's one writer, `Append`, through `internal/state`, and its one parser, `Parse`.

`lym report timing` reads the record at a run's archive tag or branch tip.
It counts each wait under a wait kind of the same name, beside `parent_review`, `escalation` and `halt`,
so the waits show per run and per bucket and come out of the run's active time.
A record that does not decode, or a wait of an unknown kind, is a finding.

## Finished runs are no longer read as in flight

`lym report timing` read every pair records branch with no archive tag at its tip as in flight while its pair stood,
and ran its last phase to the snapshot.
It now reads a branch of a selected recipe whose shed state is done as a finished run, in the new state `finished`, whether or not its pair is live.
Its span closes at its own last stamp, the Friction-Reflect record.
Like a run in flight, it enters no phase median, since medians stay over runs with an archive tag.
A done branch with no live pair is no longer left out as abandoned.

## Design decisions

- **The queue wait is the parent lock's own queue.**
  The landing queue holds no wait of its own between the batch wait and the parent lock:
  a run whose batch another run lands waits for the lock that run holds.
  The record therefore splits the parent lock wait by what held it up, another run's turn or another run's lock.
  The three kinds never overlap.
- **Each wait is written as it ends, not once when the run ends.**
  A Finalize that fails and runs again, or a run resumed in a new process, keeps every earlier wait,
  and the record holds them all when the run ends.
  A failed write is logged and never stops a landing.
- **A review row is a row in a segment holding a Bouncer row,** the same notion the recipe's review budgets use.
  A recipe with no such segment, such as pawl, has no last review row, and its runs are waited for as before.
- **Parent-Align's lock waits are not recorded.**
  Only Finalize's guard tells its waits to the record, including the lock it takes to read the local parent tip before its lock-free merge.

## Tests

- `TestGatherBatch` gains a run at the last review row that is due within a 20-minute window and is not waited for.
  Its rows also check that a wait that lasted is the one `landing_batch` wait in the record and that a wait that did not leaves no record.
- `TestParentGuard_EnsureTakesFreeLockAndWaitsBehindAnother` drives a real lock store through a holder, a turn queued first and that run's hold.
  It checks that the guard tells the stretches `parent_lock`, `lock_queue` and `parent_lock`, each starting where the one before ended.
- `TestLastReviewRow` pins the last review row of the darn, tapestry, hardener and pawl recipes and the refusal of an unknown recipe.
- `TestGatherRuns` expects `Code-Burler-Fix` as a darn run's last review row.
- `TestComputeTiming` gains a done pair branch, live and not live, read as finished at its Friction-Reflect stamp with no median.
  It also gains a landed run whose record counts each landing wait under its kind and out of active time, with an unknown kind as a finding.
- `internal/landingwait` tests the writer's append order and its keeping of unknown keys, and the parser's tolerance and refusal.

## Merge danger

**Door:** one-way
**Blast radius:** landing

The landing wait record is a new tracked record format that one binary writes and another reads, so a revert leaves the records already written.
A mistake in the batch wait's filter changes which runs share a landing batch and its one gate run.
