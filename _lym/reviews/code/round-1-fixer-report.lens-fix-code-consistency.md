```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings and against each finding's set.

**Sets left unchecked or only partly checked:**
- F3, F5, F6: I compared only fields named `*Error` or `*Err` between the base tests and the current ones. A lost stop driven by any other kind of field is unchecked.
- F1: the takeover walk that `9dd1a2bb8` deleted from `takeover_test.go` was not read. The removal, teardown and records-landing diffs show no lock or field check lost there.

**Findings:**

1. **LOW**, the F2 rows added to `TestReconcileSweepFlow`: they restore `NamesError` and `MarkerLayoutError`, but the twin stops of the same sweep that also lost their only rows are still undriven.
   - `WiredNamesError` is the other "unread wired names" stop (`internal/fabriccore/reconcile.go:528`, set at `internal/fabricengine/reconcile.go:181`). The base test drove it with its `unwirable` pair, and no test sets it now. Without the stop, the sweep would list `ActionJunctionWire` with the names from a failed read.
   - `MoveError` is an unread move record (`reconcile.go:339-343`). The base row `UnreadMoveRecord` drove it, and the kept `MoveRecordTouchesNothing` row sets only `MoveStanding`. Without the stop, the sweep would go on to work on a pair that may be in the middle of a move. That is the costlier of the two.
   - `BranchError`, `RepoRootError`, `MigratedError` and `ScanError` also lost their rows. The last is only a note, and I did not judge whether any of these four guards a record.

F1, F7 and F8 agree with their siblings. No other test or description line I checked contradicts the change. The figures 11805 and 1727 match the line count and the gate run.

**Tool calls:**
1. `git show 9dd1a2bb8` on the removal, teardown and landing tests: the old drivers were not in context.
2. `git show --stat` and the `pairpush_test.go` diff: the records-landing driver was not in context.
3. Grep for F8's untested claims, the description's figures and the `walkFlow` callers: these test hits were not in context.
4. A loop listing error fields that base tests set and no current test does: the base tests were not in context.
5. `git grep` of those fields at base `50dcbeaf6`: the base rows were not in context.
6. Grep of the sweep stops in `reconcile.go` and `fabricengine/reconcile.go`: those lines were only partly in context.

I created no throwaway repository.
