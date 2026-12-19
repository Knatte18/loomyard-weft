```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for disagreement with its surroundings (fix-consistency).

1. **LOW**, `00-overview.md`, `## Card Index`, line for card 13: the line was left as it was while the card was rewritten.
   - The index still reads "fold reportengine's cost, fixer, decoder, rounds and read-count tests into tables".
   - Card 13 now also folds the wakes, weeks, run-selection, landings and full-run tests into `TestCompute`, per the new "one Compute table test" decision.
2. **LOW**, `00-overview.md`, Decision "one Compute table test": its first clause says "The `TestCompute_*` tests that drive `Compute` become one table, `TestCompute`".
   - `TestCompute_ReadsBattenStatusesOnlyOverEachRunsSpan` and `TestCompute_ReadsEachBoardCommitOnceFromTheWindowOn` are `TestCompute_*` tests that drive `Compute`.
   - Card 13 puts both in `TestReportReads`, not in `TestCompute`. The first clause should except the read-count tests.

The count figures (cards 2, 4, 5, 9, 13 against the overview), the line ceilings' sums, the new **After:** entries and the card 10 moves agree with each other.

No further tool calls, and no throwaway repository created.
