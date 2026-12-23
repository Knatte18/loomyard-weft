# Fold gitrepo's write, push, fetch and lock tests into three flows

`internal/gitrepo` had narrow tests per operation for commits, merges, resets, pushes, deletes, fetches and the remote-refs lock,
many of them building a repository of their own for a few assertions.
Three flows over shared repositories replace them, to cut test code and git calls.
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
| Test lines | 6,649 | 4,494 |
| Top-level tests, `TestMain` left out | 47 | 19 |
| Git calls of a whole-package test run | 2,483 | 1,373 |

## The flows

- `TestLocalWrites` takes one repository from an unborn `HEAD` through commits, staging, merges, cherry-picks, resets,
  a chain import and a reflog expiry.
  Its merges stand in `merge_integration_test.go`.
- `TestPushAndFetch` pushes and deletes from one clone to two bare remotes, and fetches and pulls in a second clone.
  It holds every row of where a default push goes, stale leases, and two refs with the same tail.
  It also holds the push rounds, and a fetch that must leave local tags.
- `TestRemoteRefsLock` starts the fetch and pull calls behind one held lock, and the push and delete calls behind a later one,
  where each method had a clone and a wait of its own.
  A linked worktree shares the lock.

`TestInvalidRevisionsAreRefusedBeforeGitRuns` now also holds the refusals of a malformed revision by the writes,
and of an empty lease by `DeleteRemoteBranchLeased` and `DeleteRemoteTagsLeased`.
`UpdateRemoteBranchLeased` is now also checked for how it reports an authentication refusal.

## Kept beside the flows

- `TestUpstreamSHA` and `TestRemoteFetchRefspecs`, which `PATTERN-single-repo-hub` names, now share `upstream_integration_test.go`.
- `TestHoldRemoteRefs_PassesTheHostWaitAndPauseGateBeforeTheLockAndSleepsNeitherUnderIt` moved to `remoterefsgate_integration_test.go`.
- `TestValidSHA`, `TestRefNamespace`, the two offline push retry tables and the source scans.

## No longer checked

Among the dropped checks:

- That `Files` of tracked paths over an index in conflict answers as `git ls-files` does.
- That a second `ImportChain` of the same chain yields the same commit names.
- That a real remote's refusal of a tag, printed under its short name, is retried.
  The offline retry tables hold the rule, and a break fails the push with an error.
- That picking a root commit whose change is already carried drops it.
  A break answers an error and loses no commit.
- The message of a `CommitPathAllowEmpty` commit, and that such a commit of an unchanged path has its parent's tree.
- The message and file content of a cherry-picked commit.
- That a hook rejection of `UpdateRemoteBranchLeased` without authentication wording is not reported as a lost lease.
- That concurrent first `PushRebaseFree` pushes from several linked worktrees all succeed beside concurrent fetches.
  The concurrent step now calls `PushBranch` on handles of one clone.
- `Fetch` and `Pull` in a repository with no remote.
- That the merged tree of a conflict holds conflict markers, which git writes.
- That `ConflictedFiles`, `MergeHeads` and `UntrackedFiles` answer an empty list rather than nil.
- The wording of errors: the repository path, the command to run, the leased commit, the tag name and git's rejection line.
  The flow still checks that `Fetch` and `Pull` leak no raw `fatal:` line.

The commit messages give the reason for most removed checks.

## To check by hand

- No test drove a leased branch or tag deletion with an empty lease, and `DeleteRemoteTagsLeased` had none of an invalid lease.
  Check the rows added for both in `internal/gitrepo/invalidargs_test.go`.
- The `Loosened-Check:` reasons of commit `5e85ab742`, such as "wording" or "a break answers an error",
  are judgments and not measured causes.
  They cover checks left out of the local writes, in `localwrites_integration_test.go` and `merge_integration_test.go`,
  and of fetch, pull, push and remote deletes, in `push_integration_test.go`.

Nothing ran on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
