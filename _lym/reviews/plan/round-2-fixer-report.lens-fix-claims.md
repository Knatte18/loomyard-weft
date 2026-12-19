```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the sentences the F6 fix added or rewrote.

**MEDIUM: step 5 `grep` check contradicts step 2's fold branch** (cards 9, 14 and 20)
- Step 2, new text: "A listed candidate goes only when every test its `Covering tests` column names stays after the cut … otherwise it stays, or its case becomes a row of a test that stays."
- Step 5, new text: "Check with `grep` that every covering test named for a deleted candidate still exists."
- A candidate folded into a row no longer exists as a test, so it counts as deleted. In that branch its covering tests may be deleted, which is why it was folded, so the `grep` check fails on a deletion step 2 allows. The older "otherwise the case becomes a row of the kept test" branch for an unheld rule has the same problem.
- Step 5 also names no action when the check fails, since the old "restore" instruction was removed.
- Suggested wording: limit the check to candidates deleted without folding their case into a row, and on a missing covering test restore the candidate or fold its case into a staying test.
- The overview's "A listed candidate goes only when…" sentence has no fold exception either.

The other claims hold against `cmd/testtiming/redundancy.go` and `internal/testcover/verdict.go` as read:
- The report prints no covered blocks.
- The table has a `Covering tests` column and omits kept tests.
- A removable row's covering tests come from the tests the greedy pass keeps.

Tool calls: none. No throwaway repositories created.
