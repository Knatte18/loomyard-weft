# Fold gitrepo's write, push, fetch and lock tests into three flows

`internal/gitrepo` had one test per operation for commits, merges, resets, pushes, deletes, fetches and the remote-refs lock.
Most built a repository of their own for a few assertions.
Three flows over shared repositories replace them.
Production code is unchanged but for two comments in `pull.go`, which named test files that are gone.

A narrow test stays, or its assertion moves into a flow, when nothing else guards one of these risks:

- work is lost;
- something lands without its checks or review;
- a push hits the wrong place;
- a worktree or branch in use is taken for free;
- a record or a run state is written wrong.

A refusal counts once for each method that must make it.

| `internal/gitrepo` | Before | After |
|---|---|---|
| Production lines | 8,900 | 8,900 |
| Test lines | 6,649 | 4,458 |
| Top-level tests, `TestMain` left out | 47 | 19 |
| Git calls of the whole package, `tiergate` level 1 | 2,483 | 1,376 |

The last count was measured before two reads of tracked files joined `TestLocalWrites`; one of them runs git once.

## The flows

- `TestLocalWrites` takes one repository from an unborn `HEAD` through commits, staging, merges, cherry-picks, resets,
  a chain import and a reflog expiry.
  Its merges stand in `merge_integration_test.go`.
- `TestPushAndFetch` pushes, deletes, fetches and pulls with one clone and two bare remotes.
  It holds every row of where a default push goes, stale and empty leases, and two refs with the same tail.
  It also holds the push rounds, and a fetch that must leave local tags.
- `TestRemoteRefsLock` starts all waiting calls behind one held lock, where each method had a clone and a wait of its own.
  A linked worktree shares the lock.

These are the only new top-level tests, and each replaces several.
`TestInvalidRevisionsAreRefusedBeforeGitRuns` now also holds the refusals of a malformed revision by the writes.
Of those, `MergeFFOnly`, `MergeTreeStages` and a parent of `WriteCommitTree` had no such test before.
`UpdateRemoteBranchLeased` is now also checked for how it reports an authentication refusal.

## Kept as they were

- `TestUpstreamSHA` and `TestRemoteFetchRefspecs`, which `PATTERN-single-repo-hub` names, now share `upstream_integration_test.go`.
- `TestHoldRemoteRefs_PassesTheHostWaitAndPauseGateBeforeTheLockAndSleepsNeitherUnderIt` moved to `remoterefsgate_integration_test.go`.
- `TestValidSHA`, `TestRefNamespace`, the two offline push retry tables and the source scans.

## Removed tests

| Test | Covered by |
|---|---|
| `TestCommitAndReadPrimitives`, `TestCommitEmpty`, `TestCommitPathAllowEmpty`, `TestStageTrackedAndUntracked` | `TestLocalWrites` |
| `TestMergePrimitives`, `TestMergeTreeStages` | `TestLocalWrites` |
| `TestCherryPick`, `TestResetHard`, `TestResetKeep`, `TestHistoryRewrites` | `TestLocalWrites` |
| `TestPush`, `TestUpdateRemoteBranchLeased`, `TestPushBranch`, `TestDropRemoteTracking` | `TestPushAndFetch` |
| `TestPushRebaseFree_ADefaultPushGoesToTheRemoteTheSettingsPick` | `TestPushAndFetch` |
| `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` | `TestPushAndFetch` |
| `TestPushBranch_APushWithNoTrackingRefToWriteLandsAndRecordsNothing` | `TestPushAndFetch` |
| `TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush` | `TestPushAndFetch` |
| `TestDeleteRemoteBranch`, `TestDeleteRemoteTagsLeased` | `TestPushAndFetch` |
| The three `TestFetch_*` tests, `TestPull`, `TestRemoteFailurePaths` | `TestPushAndFetch` |
| `TestHoldRemoteRefs_OneLockServesEveryWorktreeOfARepository` | `TestRemoteRefsLock` |
| The four `TestRemoteRefsLock_*` tests | `TestRemoteRefsLock` |
| `TestPushWithRetry_RetriesARealRefusalOfATagPushedByItsFullRef` | Nothing against real git; the offline retry tables hold the rule |

## No longer checked

- That a real remote's refusal of a tag, printed under its short name, is retried.
  A break there fails the push with an error.
- That picking a root commit whose change is already carried drops it.
  A break answers an error and loses no commit.
- `Fetch` and `Pull` in a repository with no remote.
- That the merged tree of a conflict holds conflict markers, which git writes.
- That `ConflictedFiles`, `MergeHeads` and `UntrackedFiles` answer an empty list rather than nil.
- The wording of errors: the repository path, the command to run, the leased commit, the tag name and git's rejection line.
  The flow still checks that `Fetch` and `Pull` leak no raw `fatal:` line.

The commit messages list every removed check with its reason.

## Not run

Nothing ran on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
