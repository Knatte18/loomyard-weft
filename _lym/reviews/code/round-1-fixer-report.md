---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: renamed `swapPushRecorder` to `registerPushRecorder` and `SwapPushRecorderForTest` to `RegisterPushRecorderForTest`.
  The doc comments open with the new names, and the `pushRecorder.Err` comment now reads "Err is returned for each recorded push, nil unless a test sets it."
  Every caller in the five other files in `internal/fabricengine` was renamed.
  Committed as one commit.
- Verify: `go vet ./internal/fabricengine` passed, and `lym gate test ./internal/fabricengine` passed tier0 (643 passed, 0 failed).
  The gate skipped 389 tests, which I take to be the integration-tagged ones; I did not run them.
  No test or assertion was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the comment at `internal/fabricengine/commit.go:49` ("tests swap it for a recorder") may be stale.
  Disputed, premise false: `coalesce_test.go:297` and `:353` still swap `spawnDetachedPushFn` directly, so the sentence is true.
- fix-consistency, LOW: the `TestCommit_InvokesPushRecorder` doc is still correct.
  The lens recorded it as checked, so no change is needed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

- Self-check finding on `internal/fabricengine/commit.go:49`.
  Ground: premise false.
  Evidence: `internal/fabricengine/coalesce_test.go:297` and `internal/fabricengine/coalesce_test.go:353` replace the seam, so "tests swap it for a recorder" still holds.

## Deferred

Nothing deferred.

## Rulings

No ruling reached me.
