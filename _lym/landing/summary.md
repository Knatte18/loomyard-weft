# Drop gitrepo's rebasing push and fold its read tests

`internal/gitrepo` loses the push that recovered from a rejection with `pull --rebase`.
Nothing outside the package's own tests called it.
The package's narrow read tests are folded into three broad flows, to cut test lines and the git calls a test run makes.

## What changes

- `Push`, `PushCoalesced`, `pushWithRebaseRetry`, `ErrPullRebaseFailed` with its error type, and the `pushSleep` field
  are deleted.
  `PushRebaseFree`, `PushBranch`, `PushCommit` and the leased pushes behave as before.
- The object store's `indexBuilds` and `reindexCount` counters are deleted.
  Production code wrote them and only tests read them.
- `pushWithRebaseRetry` leaves the pinned list of methods that run git in `cmd/lym/gitrepoboundary_test.go`.
- The package documentation, and comments in `internal/fabricengine/bolt.go` and `internal/fabricengine/index.go`,
  no longer describe the deleted recovery.
- Test fixtures publish through `PushRebaseFree` and stand in `fixtures_test.go`.
  The hook in `testmain_test.go` that let the test binary run a child process is gone with its last user.

`rebaseRetryTriggers`, `PushLockPath` and `HasUnpushed` stay, since live code uses them.

## Figures for `internal/gitrepo`

| | Before | After |
|---|---|---|
| Production lines | 9,020 | 8,900 |
| Test lines | 9,301 | 6,649 |
| Top-level tests | 78 | 47 |
| Git calls of one whole-package tier 1 test run | 3,283 | 2,487 |

## Where the read tests went

- `TestGitReads` reads one dirty clone and one built commit history with fixed dates.
- `TestParity` compares with git's own answers, now also on an unborn `HEAD`, with more reads on a linked worktree,
  and on that worktree through a directory link.
- `TestWorktreeTarAndExcludePatterns` carries one checkout to a store as packs and tar streams.

One top-level test is new: `TestInvalidRevisionsAreRefusedBeforeGitRuns`.
It holds in one table the refusals of a malformed revision that the removed tests and steps checked,
and starts no git.

`TestObjectStore_ReleaseReturnsPackIndexMemory` stays as a narrow test, since it alone holds a heap bound.

## Removed tests

Covered by `TestGitReads`:

- `TestHistoryReads`, `TestFirstParentReads`, `TestReportReads`, `TestAheadBehind`, `TestCommitDetail`
- `TestRemoteURL`, `TestLocalConfig`, `TestWorktreeChangedFiles`, `TestTrackedRootEntries`

Covered by `TestParity`:

- `TestCurrentSHA`, `TestParity_UnbornHEAD`, `TestLinkedWorktree_Parity`, `TestHeadBranchThroughGit`
- `TestGoGit_NonRepoPath_ErrorsWithoutRetargetingParent`, `TestGoGit_FailedOpen_NotCached`

Covered by `TestWorktreeTarAndExcludePatterns`:

- `TestTreePackCarriesACommitsTreeToAStore`, `TestWorktreeChangesAndWriteFilesTar`
- `TestWorktreeChangesCountsTheExecutableBitOnlyWhileFileModeIsOn`

Covered by `TestInvalidRevisionsAreRefusedBeforeGitRuns`:

- `TestIsAncestor_RejectsInvalidArgs`, `TestAncestorSHAs_RejectsInvalidTip`, `TestMergeBase_RejectsInvalidArgs`
- `TestCommitsNotIn_RejectsInvalidArgs`, `TestResetHard_InvalidSHA_RejectedBeforeGitSpawn`

Covered elsewhere:

- `TestHasUnpulled`: `TestUpstreamSHA`, which also checks `HasUnpushed` at each stage.
- `TestMixedBackend_PreWarmedHandleSeesCLICommit` and
  `TestSHAExists_MixedBackend_CrossInstanceReindexSeesWriteFromOtherRepo`:
  `TestMixedBackend_RepackBetweenCommitAndRead`.
  It checks the returned commit name after `StageAllAndCommit`, not after `StageAndCommit`,
  which ends with the same read.
- `TestPlainPushPrimitives_ExhaustedRetryWrapsSentinelAndNeverRebases` went with the `pushSleep` field it needed.
  See the first item under "To check by hand".

Covered by nothing, because the code is gone:

- `TestPushCoalesced`, `TestPush_NoRemoteConfigured_SurfacesGitError`
- The steps of `TestPush` that drove `Push`.

Covered by nothing, because a fault there is cheap:

- `TestLandedPush_LeavesTraceLine` checked a log line.
  It did not test the deleted push and only published through it.
- `TestMergeResolveSHA` checked `ResolveSHA`.
  Pushes in the remaining tests still resolve a branch through it,
  but no test requires its error for an unknown ref any more.
  It did not test the deleted push and only published through it.
- `TestPushLockPath_InGitDirAndCreatedThereByPushCoalesced` checked a path made of the git directory and a constant.
  `TestParity` checks the git directory.

Some steps inside kept or folded tests are dropped with no replacement:

- The bound on how far `HeadContains` and a limited `Log` walk, the check that handles share one decoded index,
  the check that a second open returns the cached handle, and the check that reads of an absent commit reindex nothing.
  These guard speed.
- The check that an idle object store drops its cached decoded objects.
  It guards memory, and `TestObjectStore_ReleaseReturnsPackIndexMemory` does not replace it.
- The error from `ChangedFilesSince` for a well-formed SHA that the repository lacks.
- `BranchRefs` over a branch that points at a file's content, first parents of an orphan commit,
  and `HeadContains` on an unborn `HEAD`.
- Five of the seven reads after a repack; all seven share the one retry that the two kept reads drive.
- The check that an open handle does not block `git worktree remove` after a forced garbage collection.
  `TestParity` still removes a worktree whose handle is open.
- Eight concurrent readers of one handle.
  Each got the answer a single read gets, and a data race there shows only under the race detector.
- Two readers sharing one index rebuild.
  That one rebuild served both was read from a deleted counter.
- `WorktreeChangedFiles` on a clean checkout.
  The dirty checkout runs the same status filter, which skips every unchanged file there too.
- `TrackedRootEntries` on an empty index, which answered an empty list rather than nil.
  Its caller outside the package ranges over the list, so either one serves.

## To check by hand

- How an exhausted push retry is reported, in `internal/gitrepo/pushretry_test.go`.
  The deleted exhausted-retry test checked it through `PushRebaseFree`.
  `TestPushWithRetry_RetriesOnlyRetryableRefusalsUpToTheBound` now passes each exhausted error
  through `mapPlainPushError` and requires `ErrPushRetriesExhausted`, not `ErrPushRejected`.
  No test drives a push method through a retry, so check that this is enough.

## Not run

Nothing ran on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
