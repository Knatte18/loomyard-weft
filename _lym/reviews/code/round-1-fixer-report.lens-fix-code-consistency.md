```yaml
lens: fix-code-consistency
outcome: reported
```

Checking the fix against its surroundings: unchecked sets are none (F1's five relations and F2's up-to-date rows checked from context; F3's search rerun; F4 and F5 are single sites).

1. LOW. `_lym/landing/summary.md`, the paragraph "These functions no longer have a unit test in this package …" (F3): four functions that lost their direct unit test are named nowhere in the summary: `ClassifyEntry`, `IsOwedClass`, `PushStep` and `ShallowestHolder`.
   - At the merge base, `originjudge_test.go:174`, `failedpush_test.go:361`, `failedpush_test.go:240` and `anchor_test.go:55` called them.
   - No `internal/fabriccore/*_test.go` names any of them now, and `summary.md` doesn't either.
   - The new sentence "The list was made by searching the tests for each name" reads as if the list were complete.
   - The same search also turns up `LandedConcludeCommit`, `MergeAttemptIncomplete`, `BothSidesAlreadyUpToDate` and `MergeGuardReasons`. The removed-test entries for `TestMergeRecord` and `TestMergeReasons` plausibly cover these.
   - I did not check whether a kept test reaches the four through another function.

Tool calls:
1. Searched the functions the base tests named that no test names now, counted against `summary.md`: my context held only the review's partial list.
2. Read the base test lines for the unlisted names and the branch log: my context did not hold the base test files.

No throwaway repository was created.
