# Let a parent push wait for a run still landing instead of refusing it

## Problem

Finalize makes the landing commit on the parent branch under the parent lock.
It then commits its own records and only after that records the landing for the parent's pusher.
A parent pusher pass in that gap found a landing commit that no landing recorded.
It treated the commit as a blocker and recorded a held-back failed push.
That record raised a notice advising `lym loom resume` on a run that was finishing, or a rebase that drops the landing commit.
An orchestrator following the rebase advice would remove good work from the parent branch.
The record cleared on its own once Finalize recorded the landing, so the notice was false.

## Change

`internal/runpusher` now tells a run that is still landing from one that has stopped:

- `ParentDeps` gains a `RunLanding` seam.
  It reports whether the run's status reads running and its driver lock or run lock is held.
  The live seam in `parentseams.go` reads the run's status file and probes both locks without blocking.
- `unrecordedBlockers` marks the blocker of an unrecorded landing commit whose run is still landing.
- `refusal` gains an `awaited` list.
  A marked blocker holds back every tip that carries its commit, as before.
  Instead of a reason and a way forward, it adds an awaited cause.
- `settleParent` records a refusal only for real reasons.
  An awaited cause alone returns an owed retry wrapping `errParentOwed`, so the pusher backs off and tries again with no notice.
  Finalize's `RecordLanding` sets the push-now mark and wakes the pusher, so the retry follows the landing record at once.
- An unrecorded landing commit whose run has halted, or whose driver is gone, is still refused with the same reason and way forward as before.

An older recorded landing whose tip does not carry the awaited commit is still pushed in the same pass.

## Design decisions

- Liveness is read from the run's status and its driver and run locks rather than from the parent lock.
  This matches the condition the notice should follow: a run that halted or lost its driver needs a hand, and a running one does not.
- The check does not require the run's current row to be Finalize.
  A run makes its landing commit only at Finalize and records it before that row ends, so a running run with a live driver whose landing commit stands is still in that row.
  Leaving out the row name also keeps `runpusher` free of a recipe row constant.

## Tests

`internal/runpusher/parent_settle_test.go` drives `settleParent` over fake parent seams and a real push ledger:

- a run still landing holds the push back, records no refusal and returns an owed retry;
- an older recorded landing is pushed while a newer run is still landing, and the pass still returns an owed retry;
- a halted run's unrecorded landing commit records the refusal as before.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
