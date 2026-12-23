# fabriccore: push, merge, removal and takeover tests cut to outcomes

The rule tables in `internal/fabriccore` held many rows that only pinned a message,
the order of reads, or an input the rule ignores.
This change cuts the tables for push, pull, replay, Bolt, origin, merge, landing, removal, teardown, takeover and anchor
to about one row per outcome.
A row stays when it guards one of these:

- lost work
- a landing without its checks
- a push to the wrong place
- a pair removed while in use
- a record or run state written wrong

Where a flow table and a verdict table ran the same snapshots, one table now checks both.
Order rows stay only where the order is the guard, such as a tag before a delete or a record written before a merge starts.
The only production edit is a comment in `mergereasons.go`; no production symbol is added.

For `internal/fabriccore`, before and after:

| | Before | After |
|---|---|---|
| Production lines | 15545 | 15545 |
| Test lines | 11813 | 10079 |
| Top-level tests, without `TestMain` | 137 | 123 |
| Tests run, subtests included | 1730 | 1290 |
| Git calls in the package's tests | 0 | 0 |

## Removed tests

- `TestSquashTrailer`: the squash test in `internal/fabricengine` still reads the trailer.
- `TestTrackingValues`: the pull test in `internal/fabricengine` runs over an origin that was really rewritten.
- `TestSidesProgressed` and `TestFlaggedLoopNext`:
  `TestPairPushLock_PushSendsTheCommitsMadeWhileItWaited` in `internal/fabricengine` runs the push loop.
- `TestRemoteDivergenceWayForward`: now a subtest of `TestDecideRemoteReset`,
  which keeps the text that tells the operator to discard work.
- `TestOtherRunLandings`: `TestHandOverFlows` keeps the row that leaves another run's landing alone.
- `TestMergeRecord`: the merge flow tables check an attempt that missed a side, a committed merge and an up-to-date one.
  No row covers only one of the two sides being up to date.
- `TestClassifyRewrite_ReturnsAnAncestryError`, `TestDecideRemoteReset_ReadErrorIsReturned` and
  `TestDropLocalActsOn_CountErrorIsReturned`: each checked only that a read error is passed on. Nothing replaces them.
- `TestLandingsByRun`, `TestTakeoverSlugs`, `TestPendingWayForward` and `TestMergeReasons`:
  they pinned lists or wording. Nothing replaces them.

These functions no longer have a unit test in this package:
`SortOwnerArchives`, `CleanupSkippedReasons`, `RemoteWarpSkippedReason`, `TeardownNotice`, `TeardownWayForwards`,
`TeardownLockRefusal`, `AnchorMoveCommitMessage` and `AnchorWireRule`.
`ConflictPathVisible` is reached only through `UnifyConflictPaths`, and no row uses a Windows path separator.

## Narrow tests that stay

| Test | What a break would cost |
|---|---|
| `TestClassifyEntries` | A live run is torn down, or another machine's run is taken as this one's |
| `TestEndedWalkFloor` | A run is judged ended from the wrong part of origin's history, and its work is set aside |
| `TestFinalizeEntered` | A replay drops an ended run's commits |
| `TestMergeFailedPush` | The failed-push record is written wrong |
| `TestUnifyConflictPaths` | A conflict in the records is hidden and the merge goes on |
| `TestTeardownResult` | A failed archive or delete is reported as done, so the pending teardown is lost |
| `TestAnchorRules` | An anchor move discards edits it did not make, or records are read at the wrong anchor |
| `TestRunAhead` | Unpushed commits are taken as held on origin |
| `TestJunctionRules` | Wiring or unwiring replaces or removes a real directory |

These stay as one table each, since no test over real git reaches the rule:
`TestDescribePushLockHolder`, `TestNewestLandingOf`, `TestLandingShortSHAsByRun` and `TestFailedTeardownSteps`.
These stay with about one row per outcome:
`TestChooseOriginTargets`, `TestRecordsReadRules`, `TestRecordsSideLanding`, `TestOriginRecordRules` and `TestPrimaryWeftBranch`.

## To check

- The removed rows were judged by reading, not by breaking the code and seeing which test fails.
  The tables most worth a second look are `TestMergeFlows`, `TestHandOverFlows`, `TestRemoval` and `TestTeardownChild`.
- Only this package's tests were run. No other package's code or tests changed.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccore
