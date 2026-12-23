# Cut the pair teardown's narrow tests down to flows and risk rows

The three flows over real hubs in `internal/pairteardown` now assert some of what narrow tests over fakes held,
and the tables over fakes are trimmed.
The repository guards stay, such as the enforcement tests and the check of row names against the recipe.
Other narrow tests and rows are kept for guarding one of these risks:

- work is lost;
- something lands without its checks or review;
- a push hits the wrong place;
- a pair in use is removed;
- a record or a run state is written wrong.

A refusal counts once for each verb that must make it, since a table over the rule does not show that the verb asks it.

| `internal/pairteardown` | Before | After |
|---|---|---|
| Production lines | 4627 | 4606 |
| Test lines | 6609 | 3806 |
| Top-level tests, `TestMain` left out | 45 | 33 |
| Git calls of the whole package, `tiergate` level 1 | 1906 | 1875 |
| Git calls of the whole package, `tiergate` level 2 | 2171 | 2163 |

## Production code

`removeThrough` calls `fabricengine.Topology` directly.
The `pairRemover` interface had that one implementation and a test fake, and both the interface and the fake are gone.

Injection points that only deleted tests varied are gone too:
the clock and remove function of `logArchive`,
the client opener and record-found parameters of `closeOpenPullRequest`,
and the restore function `InstallRunMailDropper` returned.
Behavior is unchanged.

## What the flows now assert

- `TestRun_RemovalsEndTheSessionAndRemoveThePair`:
  a landed pair's board entry is done, its push ledger entry and account row are gone,
  a cancelled run's record is deleted with the deletion committed, and a running run's record stays.
- `TestRun_RefusalsLeaveTheSessionAndStrandsLive`:
  a live driver strand refuses a caller that refuses a busy pair,
  and so does each of the run, loop and driver locks, with an error that names that lock.
  A landing still owed refuses `Run`, `RemovePair` and `EndForCancel`,
  both when the pair's own landing is owed and when the pair holds a child's.
- `TestEndSession_LoopHandOverAndGoneWorktree`:
  the loop's pid file holds the teardown's mark, a run that reads running keeps its claim,
  and a removal told to drop the run's record drops it.

`TestSettleClaim` is a table over every settlement of a board claim.

## Removed tests

| Test | Covered by, or why it needs no cover |
|---|---|
| `TestRemovalSeams` | The run record steps of the removal and gone-worktree flows; the branch a warning names is none of the risks |
| `TestRemovePair_DropsTheRemovedPairsAccountRow` | The removal flow |
| `TestSettleClaim_DraftEntryOfFinalizeLessRun` | `TestSettleClaim` |
| `TestProbeQuietSeesTheGoDriverLock` | The held-lock step of the refusal flow |
| `TestSettleBoardClaim_RunningBattenRecordWayForward` | Holds the wording of a warning |
| `TestRemoveThrough_HandsTheRequestToTheOriginRemoval` | Nothing replaces it; see Limits |
| `TestCloseOpenPullRequest` | A pull request left open is none of the risks |
| `TestLiveStrandGUIDs`, `TestSessionsOfOtherPairs` | Pure listings, none of the risks |
| `TestLogArchive` | Trace and verify logs are no run record |
| `TestReadRun_ListingAndCache` | A listing and its cache write no record |
| `TestNewReadsAnAgentRunAtAQuestion` | Holds the wiring of one reading, whose rule `TestAllAtQuestion` keeps |
| `TestDropPairRunMail_InstalledDropper` | A lost drop leaves stale mail, none of the risks |

The standing-landing rows of `TestTeardown_CallSequence` and `TestEndForCancel` moved to the refusal flow,
and the ledger row of `TestTeardown_CallSequence` moved to the removal flow.
Other rows that went varied wording, call order or warnings, repeated an outcome, or have no replacement.
Among the last are a caller that does not refuse a busy pair going on past a surviving process or a held driver lock,
and the run reporting the survivors, the live driver or the ended processes.

## Narrow tests and rows kept for one risk each

- `TestClearWorktreeSandbox`, two rows: the clear succeeds at a subfolder anchor,
  and a failing clear verb returns an error, which is what stops a removal (pair in use).
- `TestTeardown_CallSequence`:
  a failed session end, a failed sandbox clear, an unreadable process registry and a failed end of the drift capture
  each stop the removal (pair in use);
  a local removal and a request to leave the claim do not touch the board (record written wrong).
- `TestEndForCancel`: a failed end of the drift capture stops the cancel before the session ends (pair in use).
- `TestRemovePair_ClearStray`: without the flag, a directory at the pair's path stays (work lost).
- `TestReadRun`: the row for another machine's run under a pause (pair in use, push to the wrong place),
  and the rows for a code tip missing on origin and an owed push (work lost).

## To check

- Whether the held driver lock's step in `teardown_integration_test.go` guards `probeQuiet`'s read of that lock.
  A later check returns the same error type, so only the error's text tells the two apart.
- Whether `TestReadRun` in `runread_test.go` holds that a run at `Worktree-Teardown` is past its parent merge.

## Limits

- A changed wording, call order, log line or flag default in this package can now land unseen by a test.
- No test checks which removal `removeThrough` picks for a request that discards the task branch.
  The tests of `internal/battencli` assert the request, and those of `internal/fabricengine` the discarding removal.

The research notes record that `recordingRemover` and `closeRecordingAPI` are gone
while the kept fake-driven tables still use standing fakes,
and that the [fault study](docs/research/test-cut-fault-study.md) has been acted on.

## Merge danger

**Door:** two-way
**Blast radius:** pairteardown
