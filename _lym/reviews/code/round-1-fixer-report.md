---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- **F2** (`c6dda3669`): `runFallbackCase` times its own call, and the kept-off row requires the first record's wall time to be above 0 and within it.
  - The fact the finding left unverified holds: `runFarmAttempt` reads `granted` from `time.Now`, and `finishTierRun` reads the end from `time.Now`, so the slot clock plays no part.
  - Red-check: with `record.WallSec` forced to 0 in `finishTierRun`, the kept-off row of `TestFallbacksOverAScriptedFarm` (tier1) failed with "first attempt's wall time = 0 s".
  - The commit also carries the `Loosened-Check:` trailer the original loosening lacked.
    Its measurement: with the first attempt held 1.1 s longer and the old expectation of 1 restored, the request asked for 2 seconds and the row failed.
- **F3** (`33d92c454`): `filelock.AcquireWithin` tries the lock before it starts the timeout, its doc comment says so, and `TestLocksExcludeEachOther` takes a free lock with a zero wait.
  - Red-check: with the first attempt removed, the test (tier0) failed with "AcquireWithin of a free lock with no wait left = false".
- **F4** (`c26ea5bcb`): the doc comment of `AcquireWriteLockWithin` states that a free lock is acquired however short the wait is.
- **F5** (`2f6b7f5be`): the blocked-writer subtest registers its release after the holder's stop.
  It changes no assertion, so it has no red-check.
- **F1**: `Root-Cause:` trailers are on the commits for F3, F4 and F5, with the texts the finding gives.
  No commit was amended.

Every commit's `lym gate test --guards` run passed on the package it changed.
The changed farm test, which is tier1, also passed all its rows in a run of its own before the F2 commit.

The change description (`_lym/landing/summary.md`) now names the `lymnet` fix, and `lym loom validate-description` accepts it.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW, the change description omits the `lymnet` production fix: fixed, by one sentence in the lock bullet of the description.

## Disputed

## Deferred

## Handed to the parent

## Rulings
