```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (the `fix-code-correctness` lens). I traced one concrete input per changed branch from the context I already hold.

**LOW: a concurrent review can prune a recorded-but-not-yet-standing pair**
- Changed text: `internal/prreview/review.go` (`RecordPair` now runs before `Add`) together with the prune in `internal/prreview/record.go` (`RecordPair`).
- Summary: F15's ordering opens a window the old order did not have. The prune drops every entry whose `fabricengine.WorktreePath` does not exist.
- Evidence:
  - Review A calls `RecordPair(pr-A)`. Its pair does not stand yet, because `Add` has not run.
  - Review B, started by another `lym pr review` in the same hub, calls `RecordPair(pr-B)`. Its prune sees `pr-A`'s path missing and deletes the entry.
  - A's `Add` then succeeds, so `pr-A` stands with no record. The dobby counts it an orphan and tears it down after the grace, though its pull request is open.
- Likelihood is low, since it needs two overlapping reviews in one hub. No test covers it.

Everything else I traced holds:
- **Stat switch in `Review`:** `nil` gives the already-stands refusal, a non-not-exist error gives the wrapped read error, and not-exist falls through.
- **`addFailure`:** `*ErrBranchExists` is returned by pointer at `add.go:343`, so `errors.As(err, new(*fabricengine.ErrBranchExists))` matches. Any other error is wrapped as before.
- **`errors.Join(addFailure(...), forgetPair(...))`:** it returns the add error alone when the forget succeeds.
- **`OpenReviews`:**
  - The first `ctx, cancel :=` reuses the parameter `ctx` and declares `cancel`, so it compiles (vet passed).
  - A failed `heads()`, an expired `ctx` or a failed read each leave `err` non-nil, so the pair is counted open and logged.
  - A nil reader is never called.
  - An empty record returns before the timeout is created.
- **`dobbyOrphans`:**
  - Deleting from `reviews.Pairs` inside a range is safe in Go, and a nil map ranges fine.
  - `standing` uses the same `pair.WorktreeName` that the orphan loop uses as its slug, so the two agree.
  - A `ReadRecord` error is still returned, now after the resolve warnings.
  - `DobbyOrphans` delegates with the same reader as before.
- **Red-checks:** both new tests failed with their code broken and passed after the restore, as shown in the gate output in context.
  - `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent` fails when the prune drops `pr-7`.
  - `TestDobbyOrphans_KeepsAReviewPairWhosePullRequestIsOpen` fails when `onBoard[slug] = false` is in place.
- **Callers:** the `recordPair` to `RecordPair` rename built under `go vet` and tier0/tier1 for `prreview`, `battencli`, `prcli`, `fabriccore` and `fabricengine`.
- **Untested but harmless:** no test drives a failed `Add`, so a broken `forgetPair` would go uncaught. A stale entry for a non-standing pair is dropped by the next `RecordPair` and ignored by the new standing filter, so I raised no finding.

Further tool calls: none. The context already held every file in its changed form.
Throwaway repositories created: none.
