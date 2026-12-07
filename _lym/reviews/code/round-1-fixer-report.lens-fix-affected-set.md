```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning each set-shaped finding's search against the fix.

Unchecked findings: none among F2, F4, F5 and F6 (F1 and F3 are `decision`-class and were not fixed).

Findings:

- **LOW**: `_lym/landing/summary.md`, Design decisions, "The added flows spent 0.09 to 0.62 s outside their subtests".
  The 0.62 s is `TestFinalizeQueue_LandsABatch`, which already exists in the base column (12.2 / 0.05, 5 subtests), so it is not an added flow.
  The five new names (`SingleRunLockAndBackstop`, `BatchLeavesOutRuns`, `BatchGivenUpForItsLeader`, `BisectionStops`, `IndexRowOfHandLandings`) span 0.09 to 0.24 s.
  The 0.09 to 0.62 range fits only the split flows taken together, so either the wording or the range needs to change.

The other sets are covered:

- **F2:** no test in the table has parallel subtests, so the "total minus subtests" split holds for every row.
- **F5:** the only production wiring is `internal/runpusher/parentseams.go:303`. The only fixture swap is the now-gated one at `parentpush_integration_test.go:232`.
- **F6:** `OpenHub` callers span many CLIs, so `hub` covers them.
- **F4:** the "bounds the package" clause no longer appears in the summary.

Calls made (no throwaway repositories):

1. Grepped `.scratch/fix-after.log` for paused subtests, because my context showed only the top-level results.
2. Grepped `internal` for done-write wiring and the summary for the F4 clause, because my context held only some of those files.
3. Grepped for `OpenHub` and `HubConfig` callers, because my context had only the review's partial list.
