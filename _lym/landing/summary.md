# Let a parent push wait for a run still landing instead of refusing it

Closes #480

## Problem

Finalize makes the landing commit on the parent branch before it records the landing for the parent's pusher.
A pusher pass in that gap found a landing commit that no landing recorded and recorded a held-back failed push.
The resulting notice advised `lym loom resume` on a run that was finishing, or a rebase that drops the landing commit.
Following the rebase advice would remove good work from the parent branch.

## Change

`internal/runpusher` now tells a run that is still landing from one that has stopped:

- `ParentDeps` gains a `RunLanding` seam.
  It reports whether the run's status reads running and its driver lock or run lock is held.
  The live seam in `parentseams.go` reads the status file and probes both locks without blocking.
- When `RunLanding` answers false, `unrecordedBlockers` reads `RunPastFinalize` a second time,
  so a run that finished between the two reads is not refused.
- A landing commit whose run is still landing holds back every tip that carries it, as before,
  but records no refusal and raises no notice.
  The pass returns an owed retry wrapping `errParentOwed`, and the pusher backs off and tries again.
  Recording the landing sets the push-now mark and restarts the pusher if none runs.
- An unrecorded landing commit whose run has halted, or whose driver is gone,
  is refused with the same reason and way forward as before.

An older recorded landing whose tip does not carry the awaited commit is still pushed in the same pass.

## Design decisions

- Liveness is read from the run's status and its driver and run locks rather than from the parent lock.
  The notice is for a run that halted or lost its driver, which needs a hand; a running one does not.
- The check does not require the run's current row to be Finalize.
  A run makes its landing commit at Finalize, which attempts the record before that row ends.
  A failed record is logged and the row ends anyway;
  once the run is past its Finalize, `prepareParent` records that landing again.
  Leaving out the row name also keeps `runpusher` free of a recipe row constant.

## Tests

- `internal/runpusher/parent_settle_test.go` drives `settleParent` over fake parent seams and a real push ledger:
  a run still landing, an older recorded landing beside a newer one still landing, a halted run,
  and a run that finishes between the two reads.
- `internal/runpusher/seams_test.go` covers the live `RunLanding` read against a written status and held or free locks.

## To check by hand

- The race has not been reproduced against a real landing.
  On a live hub, confirm that a parent push tried while Finalize is landing raises no notice and goes out afterwards.
- The live `RunLanding` seam in `internal/runpusher/parentseams.go` is what decides between waiting and refusing.
  Check that its status file and lock paths are the ones a running driver writes and holds;
  its test writes and locks them itself rather than starting a driver.
- A run that finishes between the liveness reads in `unrecordedBlockers` (`internal/runpusher/parent.go`)
  must not be refused.
  Check that the second `RunPastFinalize` read covers each order of the run's last writes and lock releases;
  the test drives one order through fakes.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
