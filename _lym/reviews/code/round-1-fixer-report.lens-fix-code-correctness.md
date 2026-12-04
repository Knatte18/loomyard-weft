```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code correctness of the `freeLeaderLock` change, its two call sites, and the `leadsBatch` doc edit.

No findings.

Traced inputs:
- **`needsSession` path (`finalize.go`), run with a fixer change and a cleared outcome.**
  - `holdsFixerChange` reads the attempt record's `Baseline` and returns true, since `leadsBatch` does not touch the record.
  - `keepOutOfBatches` reads the entry, finds the outcome empty, and sets `failed` at the task head.
  - `freeLock` runs and `nil` is returned, matching the old `return nil`.
  - The next pass sees outcome `failed` with `action == queueAlone`, the same state the run had before `leadsBatch` cleared it.
- **`needsSession` path, run with no fixer change (`queueLead`).** `holdsFixerChange` is false, so `freeLock` runs with no write. This is the old behaviour.
- **Failing calls.**
  - A `holdsFixerChange` error returns `fail(...)` with the lock still held. The `Finalize` doc says every way out frees the lock, and the other `fail` returns on these paths work the same way.
  - A `keepOutOfBatches` error returns its `fail` ending, also with the lock still held.
  - If `Queue` is nil it returns nil, so the lock is freed.
- **Conflicted-leader path (`finalize_batch.go`).**
  - It now returns `true, fz.freeLeaderLock(ctx)`, which is `(true, nil)` on success and `(true, end)` on a write failure.
  - Callers of `leadBatch` handle `settled == true` with any `end` by returning `end`, as at `finalize.go:675`.
  - The deferred `removeDetachMarker` still runs.
- **`leadsBatch` reachability.** With a fixer change, `leadsBatch` returns true only after clearing the outcome, so `holdsFixerChange` is true on both lead paths exactly when the outcome was cleared. No other path out of `leadBatch` frees the lock with the outcome cleared:
  - `bisectBatch` sets `failed` itself, and the alone path's fixer calls `keepOutOfBatches`.
  - The batch-of-one path returns `false, nil` to the caller. It lands under the lock and restores `failed` at a failing gate, as the review's focus verdicts say.
- **Tests.**
  - F1 added no test. A break there costs one wasted chain gate and lands nothing wrong, so under the rubric it is not a finding.
  - The file-length ratchet stays at 1717, which fits the net-zero line change in `finalize.go`.

Tool calls made: none. My context already held every changed file and the review.
