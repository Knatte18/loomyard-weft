```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the F1–F4 change set.

**Findings**

1. **MEDIUM** — `internal/landingshed/finalize.go:691-694`, the twin of the changed `needsSession` site at `:666-668`.
   - The loop's `needsSession` branch still calls `fz.freeLock()` directly and returns nil. The fix changed only the earlier branch to `freeLeaderLock`.
   - A run that `leadsBatch` cleared (fixer change judged by pre-verify) reaches this loop when no batch formed: `len(members) <= 1`, `leadBatch` returned false, or a retried pass after a merge-in-required error.
   - If the merge then stops on a conflict, the lock is freed with the entry outcome-less and the fixer change still in the attempt record. That is the F1 leak, through the second path.
   - The same state exists on the first pass if `mergeNeedsSession` answers differently at `:687` than at `:662`.
   - `doc.go:99` and `PATTERN-landing.md:35` state the rule, "an entry with no outcome gets failed before its run's own fixer ... runs, so no leader takes the run meanwhile". This branch breaks it.
   - Suggested change: use `return fz.freeLeaderLock(ctx)` here too. It is safe for non-fixer runs, since `holdsFixerChange` is false for them.
   - This site was not named by the review. The `leadsBatch` doc sentence "the outcome is restored when the lead frees the lock without landing" (`finalize_batch.go:237-238`) is also false for this path.

2. **LOW** — the `doc.go:95-100` and `PATTERN-landing.md:33-35` wording lacks the restore.
   - Both say a judged run leads "with its entry's outcome cleared". Neither says the failed outcome returns when the lead frees the lock without landing.
   - The `PATTERN-landing.md:35` sentence ("gets failed before its fixer") still covers the rule in general. A one-clause addition to `doc.go` would match the new `leadsBatch` doc.
   - Optional.

**Checked, consistent**
- `finalize.go:241-242` (F2) agrees with `doc.go:95-98` and the `leadsBatch` doc.
- The `PATTERN-landing.md:30` Leader line (F3) agrees with `keepOutOfBatches` setting `failed` at `finalize_queue.go:233`.
- The ratchet value 1717 matches the `finalize.go` line count (the review's count; the fixer reports no net change).
- The `leadBatch` conflicted-leader site, `finalize_batch.go:320`, now matches the changed `:668` site.
- `finalize.go:606` (`queueMergeFirst`) never has a cleared outcome, since that action maps from outcome `conflict`, so it needs no change.

**Tool calls**
1. grep for `freeLock`, `freeLeaderLock` and the outcome-cleared wording across `landingshed` and `PATTERN-landing.md`: to find every lock-freeing site and every doc twin; the context held only the sites the review named.
2. Read `finalize.go:600-609`: to see the `:606` free-lock context.
3. Read `finalize.go:684-698`: to see the loop's `needsSession` branch.
4. Read `doc.go:93-102`: to compare the package doc with the changed wording.

No throwaway repositories created.
