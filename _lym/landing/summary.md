# Drop gitrepo's rebasing push and fold its read tests

`internal/gitrepo` loses the push that recovered from a rejection with `pull --rebase`.
Nothing outside the package's own tests called it.
The package's narrow read tests are folded into three broad flows, and its shared fixtures stand in one file.

## What changes

- `Push`, `PushCoalesced`, `pushWithRebaseRetry`, `ErrPullRebaseFailed` with its error type, and the `pushSleep` field are deleted.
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
| Test lines | 9,301 | 6,632 |
| Top-level tests | 78 | 47 |
| Git calls of one full test run | 3,283 | 2,483 |

Both runs covered the whole package on the same machine, and every test passed.

## Where the read tests went

- `TestGitReads` reads one dirty clone and one built commit history with fixed dates.
- `TestParity` compares with git's own answers, now also on an unborn `HEAD`, on a linked worktree
  and on that worktree through a directory link.
- `TestWorktreeTarAndExcludePatterns` carries one checkout to a store as packs and tar streams.

One top-level test is new: `TestInvalidRevisionsAreRefusedBeforeGitRuns`, in the area of argument checks.
It holds every refusal of a malformed revision by a read or by `ResetHard` in one table and starts no git.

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
- `TestMixedBackend_PreWarmedHandleSeesCLICommit` and `TestSHAExists_MixedBackend_CrossInstanceReindexSeesWriteFromOtherRepo`:
  `TestMixedBackend_RepackBetweenCommitAndRead`.
  It checks the returned commit name after `StageAllAndCommit`, not after `StageAndCommit`, which ends with the same read.

Covered by nothing, because the code is gone:

- `TestPushCoalesced`, `TestPush_NoRemoteConfigured_SurfacesGitError`
- `TestPlainPushPrimitives_ExhaustedRetryWrapsSentinelAndNeverRebases`; the retry tables in `pushretry_test.go` stay.
- The steps of `TestPush` that drove `Push`.

Covered by nothing, because a fault there is cheap:

- `TestLandedPush_LeavesTraceLine` checked a log line.
- `TestMergeResolveSHA` checked a read that every push in the remaining tests goes through.
- `TestPushLockPath_InGitDirAndCreatedThereByPushCoalesced` checked a path made of the git directory and a constant.
  `TestParity` checks the git directory.

Some steps inside kept or folded tests are dropped with no replacement:

- The bound on how far `HeadContains` and a limited `Log` walk, and the check that handles share one decoded index.
  These guard speed.
- `BranchRefs` over a branch that points at a file's content, first parents of an orphan commit,
  and `HeadContains` on an unborn `HEAD`.
- Five of the seven reads after a repack; all seven share the one retry that the two kept reads drive.
- The check that an open handle does not block `git worktree remove` after a forced garbage collection.
  `TestParity` still removes a worktree whose handle is open.

## Not run

Only `internal/gitrepo` and the pinned-list check in `cmd/lym` were run.
`internal/fabricengine` changed in comments only and was vetted, not tested.
Nothing ran on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** package
