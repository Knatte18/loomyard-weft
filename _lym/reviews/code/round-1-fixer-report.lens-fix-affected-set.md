```yaml
lens: fix-affected-set
outcome: reported
```

Task: check whether the F1 fix covers every way the lock is freed after `leadsBatch` clears the outcome.

Findings:

- **LOW**, `internal/landingshed/finalize.go:691-693`. The loop's `mergeNeedsSession` branch still does a bare `fz.freeLock(); return nil`, not `freeLeaderLock`.
  - A leader that `leadsBatch` cleared reaches it when `takeBatch` returns at most one member, or `leadBatch` returns false, and the entry then keeps its fixer change with no outcome.
  - It is probably unreachable on that path, because the same check at line 662 already passed under the same lock, so the parent and the task head are unchanged.
  - Not proven, though: nothing read shows the check is deterministic across the two calls.
  - The fix does not cover this site, so a cheap closure is to use `freeLeaderLock` here as well.
  - The review itself listed "no other way out frees the lock cleared" as unverified.
- **LOW**, `leadBatch` error exits (`failed(...)` at `finalize_batch.go` lines near 288, 296 and 310, plus the `gateChainCommit` ending). These end the pass through `fail`, which frees the lock, and the entry stays outcome-less while it holds a fixer change.
  - The window the fix closes reopens on an operational error, but only until the next pass. This is the same class as the F1 gap and is not covered.
  - I did not read `fail` to confirm it frees the lock.

Checked and covered:
- Sites that call `freeLock()` in `landingshed` non-test code are `finalize.go:606` (`queueMergeFirst`, where the outcome is `conflict` and `leadsBatch` never cleared it), `:692` (above), `:1382` and `:1466` (the alone-path fixers, which the review says run `keepOutOfBatches` first), `finalize_batch.go:280` (inside `freeLeaderLock`) and `:320` and `finalize.go:668` (both now go through `freeLeaderLock`).
- `leadsBatch` has a single caller, `finalize.go:651`.
- F2, F3 and F4 are single-site texts, with no set to rerun.

Tool calls:
1. `grep` for `freeLock()`, `freeLeaderLock` and `leadsBatch(` in `internal/landingshed/*.go`, to list every lock-freeing site; my context had only the two sites the review named.
2. Read `finalize.go` 598-609, to see the context of the `:606` site.
3. Read `finalize.go` 684-698, to see the context of the `:692` site.

No throwaway repositories created.
