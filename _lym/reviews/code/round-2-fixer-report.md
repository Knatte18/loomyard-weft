---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: the opening guard of `updateTrackingRefInProcess` in `internal/gitrepo/trackingwrites.go` now declines `zeroSHA1`,
  so a null new value goes to `git update-ref`, which deletes the tracking ref (commit 71985e2c0).
- F1 test: the held-locks subtest of `TestOwnBranchPlumbing` in `internal/gitrepo/ownbranch_integration_test.go`
  now pushes an all-zero sha through a worktree handle and asserts that the loose tracking ref is gone.
  Red check: with `sha == zeroSHA1` removed from the guard, the subtest ran on tier1 and failed,
  since the stat of `refs/remotes/origin/doomed` returned no error.
- From the self-check: the subtest is now named `GitDirAndWorktreeHandlesPushUnderHeldLocks` (commit 2f260ae4f).

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (the new assertion sat in a subtest named for the git-dir handle only): fixed, by renaming the subtest.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
