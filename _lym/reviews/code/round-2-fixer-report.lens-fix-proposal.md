```yaml
lens: fix-proposal
outcome: reported
```

Findings (fix-proposal lens, F1's proposals as carried out):

1. **LOW.** `snapshotReader.headRef` (`snapshotread.go`), reached through `readBranch(dir)` → `readBranchFrom(newSnapshotReader("", nil), dir)` (`reconcile.go`).
   - **Summary:** Every `readBranch` caller now has to pass `dotgit.ListWorktrees` before its HEAD read. Previously `HeadRef` alone was enough.
   - **Concrete case:** `ListWorktrees` refuses a bare repository (`worktrees.go:65-66`, "bare repositories are not supported"), a dir in no repository, and a relative path, which its doc says it does not accept. A `readBranch` call on such a dir used to answer through go-git and now returns `read the ref storage of ...`.
   - **Callers:** `readBranch` is called from `status.go:76,92`, `drift.go:30,36`, `cleanup.go:254,331` (`BoltDir`), `hubworkspace.go:322` and `reconcile.go:416`. The Bolt dir is a worktree today, so I found no concrete caller that breaks, and the gate passed at tiers 0, 1 and 2.
   - **Why it is worth knowing:** the reviewer's proposal called for the files-storage path to be unchanged. `headRef` instead adds a failure mode to it, whereas `branchTip` was already gated this way for its own callers.

2. **LOW.** `recordTrailerSHA` (`remove.go`, ~line 872).
   - **Summary:** The fix routes the existence check through the fallback but leaves the next read direct. `localBranchExists(newSnapshotReader(...), ...)` is followed by `gitrepo.New(l.WorktreePath()).RefSHA("refs/heads/"+warpBranch)`, which is a go-git read with no non-files fallback.
   - **Concrete case:** On a `refStorage=reftable` repository the existence check now passes, and then the `RefSHA` call fails with go-git's unknown-extension error. The caller sees "read the task branch tip" instead of a correct answer.
   - **Effect:** This is no regression, since the old `BranchExists` failed earlier. It means the case F1's premise names (reads that bypass the fallback) is closed in `inspectPair` but still open one call later, in code reached from `commitPendingRecords`. That path is an action rather than a field read, so it was outside the review's list.

3. **No finding on the other proposals.**
   - `HeadBranchThroughGit` uses `symbolic-ref -q HEAD`, and the red-check confirmed exit 1 for a detached HEAD.
   - `TrimPrefix(..., "refs/heads/")` matches `Short()` for every HEAD that points under `refs/heads/`.
   - `refTip` and `judgeBranch` keep the absent-branch error through the wrapped `ErrRefNotFound`.
   - `RefObject` returns the unpeeled object, which is the commit for branches and tracking refs.

Tool calls (1 of 6):
- One `bash` call combining a grep of `dotgit/worktrees.go` for bare-repository handling, a grep of `cleanup.go` for `BoardDir`, and a read of `hubworkspace.go:315-325`. I read these to check which dirs the `readBranch` callers pass and what `ListWorktrees` refuses; my context held only the callers' names.

No throwaway repositories created.
