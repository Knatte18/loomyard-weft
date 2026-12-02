---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed change was a row beside the merge-in test; a separate test raised the package's fixture builder calls to 67, over the cap of 64 (TestEngineTests_StayWithinTheBuilderCallCap). The check was added to the existing test as a first, refused round before its landed-starts round, with no builder call."
  - id: F4
    disposition: fixed
---

Nothing is pushed; each fix is its own commit, since no two findings share a changed file.

## Changes

- F1, `internal/fabricengine/bolt.go`: `readUpstream` reads `reader.repo(s.b.path).UpstreamSHA()`.
  `ErrNoUpstream` leaves the facts, any other error sets `UpstreamErr`, and a hit sets `HasUpstream` and `Upstream`.
  A pruned tracking ref fails the pull again.
- F2, `internal/fabricengine/replay.go` and `internal/fabricengine/warpforward.go`: `parentHoldsTaskWorkAt` builds a reader for the call and reads the task head through `headCommit` and the origin parent ref through `refTip`.
  `HeadContains` reads HEAD through a reader's `headCommit`, and its doc now says a repeated ask reads HEAD alone.
- F3, `internal/fabricengine/broadlocks_test.go`: `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` first holds the records write lock, changes tracked `clash.txt` while merge-in waits, and asserts a `MergeGuardError` with `WorktreeDirty()`, an unmoved HEAD and the change kept.
  It then restores the file and runs the landed-starts round as before.
  Red-check: with `clear(r.statuses)` removed from `snapshotReader.read` in `snapshotread.go`, the test ran at tier 1 and failed at the guard assertion, with git's own "commit your changes or stash them" error in place of the `MergeGuardError`.
  The break was restored, and `git diff` showed `snapshotread.go` unchanged.
- F4, `_lym/landing/summary.md`: the side-read bullet now says the rule asks twice in the under-lock phase, for the branch and for the unpushed commits, and again in the origin phase.
  `lym loom validate-description` passed.
- Self-check, `internal/fabricengine/pull.go`: removed `(*Fabric).warpUpstreamSHA`, which no read calls.

Gate: `lym gate test ./internal/fabricengine` passed tier 0, and the F3 test passed at tier 1.

## Self-check

All four forks returned a report.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, MEDIUM, `HeadContains` doc claims one ref read while a reader per call lists worktrees to learn the ref storage: fixed differently, by rewording the doc to say HEAD alone is read.
  The reader read is what F2 asks for, so the proposal stands and the claim changed.
- fix-affected-set, LOW, `(*Fabric).warpUpstreamSHA` has no caller left: fixed, by removing it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
