# Cut the pair teardown's narrow tests down to flows and risk rows

The three flows over real hubs in `internal/pairteardown` now assert most of what narrow tests over fakes held,
and the narrow tests that guard no costly mistake are gone.
A narrow test or row stays only when it alone guards one of these risks:

- work is lost;
- something lands without its checks or review;
- a push hits the wrong place;
- a pair in use is removed;
- a record or a run state is written wrong.

| `internal/pairteardown` | Before | After |
|---|---|---|
| Production lines | 4627 | 4621 |
| Test lines | 6609 | 3778 |
| Top-level tests, `TestMain` left out | 45 | 33 |
| Git calls of a whole-package `tier1` run | 1906 | 1875 |
| Git calls of a whole-package `tier2` run | 2171 | 2163 |

The `tier1` figure after the change was measured before the last commit, which edits one line of a `tier2` flow.

## Production code

`removeThrough` calls `fabricengine.Topology` directly.
The `pairRemover` interface had that one implementation and a test fake, and both the interface and the fake are gone.
Behavior is unchanged.

## What the flows now assert

- `TestRun_RemovalsEndTheSessionAndRemoveThePair`:
  a landed pair's board entry is done, its push ledger entry and account row are gone,
  a cancelled run's record is deleted with the deletion committed, and a running run's record stays.
- `TestRun_RefusalsLeaveTheSessionAndStrandsLive`:
  a live driver strand refuses a caller that refuses a busy pair, and so does each of the run, loop and driver locks.
  A landing still owed refuses `Run`, `RemovePair` and `EndForCancel`,
  both when the pair's own landing is owed and when the pair holds a child's.
- `TestEndSession_LoopHandOverAndGoneWorktree`:
  the loop's pid file holds the teardown's mark, a run that reads running keeps its claim,
  and a removal told to drop the run's record drops it.

`TestSettleClaim` is a table over every settlement of a board claim.
It takes the place of `TestSettleClaim_DraftEntryOfFinalizeLessRun` and of the claim rows of `TestTeardown_CallSequence`.

## Removed tests

| Test | Covered by, or why it needs no cover |
|---|---|
| `TestRemovalSeams` | The run record steps of the removal flow and the gone-worktree step |
| `TestRemovePair_DropsTheRemovedPairsAccountRow` | The removal flow |
| `TestSettleClaim_DraftEntryOfFinalizeLessRun` | `TestSettleClaim` |
| `TestProbeQuietSeesTheGoDriverLock` | The held-lock step of the refusal flow |
| `TestSettleBoardClaim_RunningBattenRecordWayForward` | Holds the wording of a warning |
| `TestRemoveThrough_HandsTheRequestToTheOriginRemoval` | Tested the fake of the removed interface |
| `TestCloseOpenPullRequest` | A pull request left open is none of the risks |
| `TestLiveStrandGUIDs`, `TestSessionsOfOtherPairs` | Pure listings, none of the risks |
| `TestLogArchive` | Trace and verify logs are no run record |
| `TestReadRun_ListingAndCache` | A listing and its cache write no record |
| `TestNewReadsAnAgentRunAtAQuestion` | Holds the wiring of one reading, whose rule `TestAllAtQuestion` keeps |
| `TestDropPairRunMail_InstalledDropper` | A lost drop leaves stale mail, none of the risks |

The standing-landing rows of `TestTeardown_CallSequence` and `TestEndForCancel` moved to the refusal flow,
and the ledger row of `TestTeardown_CallSequence` moved to the removal flow.
Other rows that went varied wording, call order, warnings or an outcome another row holds.
The commit's `Loosened-Check:` lines name each trimmed test.

## Narrow tests and rows kept for one risk each

- `TestClearWorktreeSandbox`, two rows: a sandbox that still runs keeps its worktree (pair in use).
- `TestTeardown_CallSequence`:
  a failed session end, a failed sandbox clear and an unreadable process registry each stop the removal (pair in use);
  a local removal and a request to leave the claim do not touch the board (record written wrong).
- `TestRemovePair_ClearStray`: without the flag, a directory at the pair's path stays (work lost).
- `TestReadRun`: the rows for another machine's run under a pause (pair in use, push to the wrong place),
  and those for a code tip missing on origin and an owed push (work lost).

## Limits

- A changed wording, call order, log line or flag default in this package can now land unseen by a test.
- No guarded line was broken on purpose to see its test fail;
  the choice of what to keep rests on reading the tests and the code.

The research notes on fakes of other modules no longer list `recordingRemover` and `closeRecordingAPI`,
and say that the kept `tier0` tables still use standing fakes.

## Merge danger

**Door:** two-way
**Blast radius:** pairteardown
