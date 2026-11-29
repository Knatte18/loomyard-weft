---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds and the push-lock release is as proposed. The proposed polling backoff was not made: after a miss the pull blocks on the lock it found held, holding nothing. That avoids the deadlock too, adds no periodic wake or up to a second of delay, and needs no wait cap."
---

# Round 2 fixer report

## What changed

- **F1** (fixed differently), commit `c48b42be8`:
  - New `acquirePushAndWriteLocks` in `internal/fabricengine/pull.go`.
    It blocks on one of the two locks and only tries the other;
    on a miss it releases the first and blocks on the one it found held.
    It never blocks while holding a lock, so it cannot deadlock against either order.
  - `pullLocked` (board) and `lockWeftForReplay` (weft) take their locks through it.
  - Not made: the proposed `TryAcquireWriteLock` loop with a backoff waking at most once a second.
    A blocking `flock` wait (`internal/lock/lock.go`) wakes only when the lock frees,
    so it falls outside `PATTERN-daemon-wakeups`, which governs polling loops.
    The fix key's unverified keep-warm cap question therefore does not arise.
  - Tests: a `TestBolt_PullThenCommitWritten` row holds `board.lock` and asserts the push lock is free while the pull waits.
    The weft replay test became `TestPull_ReplayWaitsOnOneWeftLockWithoutTheOther`, with a case for each held lock.
  - Updated the doc comments, `doc.go` and `_lym/landing/summary.md`.
    The Merge danger section is unchanged, since no restart requirement results.
- **Self-check follow-up**, commit `fix-consistency-2`: the lock-wait seam comments in `merge.go` and `export_test.go` now name a pull.
  The weft bullet of `_lym/landing/summary.md` was reworded.

Verification: `lym gate test --tier 1 ./internal/fabricengine` passed after the last change (1542 passed, 0 failed, 135 skipped).
`lym loom validate-description` is clean.

## Self-check

All four forks returned a report.

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency 1, LOW (summary's weft bullet gave the wrong cause): fixed as proposed.
- fix-consistency 2, LOW (stale lock-wait seam comments): fixed as proposed.
- fix-affected-set 1, LOW (summary omits that `HoldPairPushLock`'s path can still deadlock against an old-build weft replay): fixed as proposed, by a clause in the summary.

## Left outside this finding

- `recordHeldLanding` (`internal/loomcli/landingdeps.go`) holds the pair's push lock and then blocks on the weft write lock.
  A weft replay in a process built before this change takes those two in the opposite order, so that pair can still deadlock.
  The same pair of orders exists at the review base, so this change does not introduce it.
- `docs/research/weft-main-push-race.md` states the earlier board lock order; it was stale before this round.

## Disputed

None.

## Deferred

None.

## Rulings

None.
