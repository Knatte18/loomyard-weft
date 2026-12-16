# fabric cleanup keeps a squash-merged task branch as not landed once the default branch has moved on

`cleanup-squash-merged-landed` · Note · bug, fabric

Imported from [issue #472](https://github.com/Knatte18/loomyard/issues/472).

## What happened

`lym fabric cleanup --remote` keeps two task branches on the warp origin with this reason:

```
<n> commit(s) on the remote branch are reachable from no other ref and not landed on the parent; if the work is disposable, delete it by hand with: git push origin --delete refs/heads/<branch>
```

Both branches had a merged pull request whose head commit is the branch's tip.
Both pull requests went into a parent branch other than the default branch, and that parent no longer exists on origin.
The default branch has moved on by 35 commits since.

## Cause, read in the code at 8b174ba86

`checkUnlandedRemoteTip` in `internal/fabricengine/destroy.go` passes a tip in two cases:
another ref holds its commits, or `mergeChangesNothing` finds that merging it into the parent leaves the parent's tree as it is.
The sweep in `cleanupremotewarp.go` passes origin's default branch as that parent, whatever parent the task had.

A squash merge leaves the task's commits in no other ref, so only the second case can pass.
That case stops holding as soon as later work on the default branch edits the same lines:
the merge then conflicts or changes the tree, and the branch is kept for good.
I did not run the merge to see which of the two it was for these branches.

## Expected

A branch whose tip is the head commit of a merged pull request counts as landed.
The sweep already reads the open pull requests, so the merged ones could come from the same place.
The archive tag push and the lease on the observed tip can stay as they are.

If that is not wanted, the reason should say that the check compares with the default branch as it stands now,
and name the merged pull request when there is one.
As worded, it says that landed work is not landed.

## Workaround

Compare the branch's tip with the merged pull request's head commit, then delete the branch by hand with the command the reason gives.
