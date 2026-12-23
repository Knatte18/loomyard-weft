# fabriccore: cut push, pull, merge and removal tests to a row per outcome

This trims the tests of `internal/fabriccore` for push, pull, replay, Bolt, the failed-push record, the origin judge
and targets, ended runs, records reads, merge, landing, removal, teardown, takeover and anchor.
The tables held rows that varied a message, the order of reads or an input no rule looks at.
The only change outside test files is a comment in `mergereasons.go`.

What a row or a test now has to earn:

- A row stays for an outcome that guards work, a landing, a push target, a pair in use or a record.
- Where a flow table and a verdict table ran the same snapshots, one table checks both.
- A way forward is compared in full only where it tells the operator to discard or force something.
- A changed message, log line or order of reads can now land without a failing test.
  Among the tests removed is the one that pinned the merge reasons' wording; callers compare the reasons by constant.

Some functions lose their direct unit test:

- `LandingsByRun` is still reached by `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver` in `internal/fabricengine`.
- `MergeEndedEntries` and `WithoutRemovedPairs` are reached by `internal/boardengine/originreconcileflow_test.go`,
  and `OwedBy` by `internal/webstercli/resetflow_test.go`.
- `SidesProgressed` is run by `internal/boardengine/pushreplay_integration_test.go`,
  but no test found asserts its answer.
- Several functions that only word a message lose their own test.

These tests stay as small tables over pure rules that need no fake:
`TestMergeFailedPush`, `TestEndedWalkFloor`, `TestFinalizeEntered`, `TestUnifyConflictPaths`, `TestAnchorRules`
and `TestClassifyEntries`.
`TestTeardownResult` stays too, since it guards against a failed archive or delete on origin being reported as done.

Figures for `internal/fabriccore`:

| | Before | After |
|---|---|---|
| Production lines | 15545 | 15545 |
| Test lines | 11813 | 10105 |
| Top-level tests | 137 | 123 |
| Git calls made by the tests | 0 | 0 |

To check by hand:

- The parent-tips relation in `internal/fabriccore/parenttips_test.go`, `TestFastForwardAndParentTips`:
  a parent read as equal when it is ahead would let a landing go on top of commits that are not owed landings.
  Check the `ParentTips` rows; answering equal for an ahead tip made `ParentTips/Ahead` fail.
- An up-to-date merge read off its record in `internal/fabriccore/mergeflow_test.go`, `TestMergeFlows`:
  a wrong answer makes a landing record another commit as its own.
  Check the row `AnUpToDateStartIsReportedOffTheRecord`; it failed with `BothSidesAlreadyUpToDate` broken.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccore
