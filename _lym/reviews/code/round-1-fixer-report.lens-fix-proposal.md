```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fixer carried out (fix-proposal lens).

Findings:

1. **LOW (F1): a merge task loses the protection once its beam's pair is gone.** Changed text: `readUnderLock` in `internal/fabricengine/remove.go`, the `LandsByAncestry = err != nil || mergeTask` lines and their comment.
   - `isBeamMergeTask` reads the beam's origin record with `ReadOriginFor`. That function answers `found=false` with no error when the weft worktree or record is absent (`internal/fabricengine/origin.go:49`), so `LandsByAncestry` stays false. The proposal's "when that read fails, set it true" does not cover this case.
   - Concrete case: the beam's pair is removed, and its code branch is kept because it is unlanded. `RefuseRemoval` has no check for live children. The merge task, not yet merged into the beam, is then removed with `--remote`. `mergeChangesNothing(beam, tip)` is true for the equal-tree merge, so both copies of its branch are deleted, although the beam lacks the commit.
   - This is narrow, since it needs the beam's pair removed while its merge task still stands. I traced it by reading and did not run it.

2. **LOW (F4, and the F1 wording): the change description overstates what keeps the local branch.** Changed text: `_lym/landing/summary.md`, "Teardown keeps the branch, locally and on origin, until another ref holds its commits."
   - `checkUnlandedWork` in `destroy.go` counts `gitrepo.RemoteBranches` as holders, and that includes `refs/remotes/origin/<the same branch>`.
   - So for a pushed merge task the local branch is deleted, and only origin's copy is kept (`checkUnlandedRemoteTip` excludes the same-name copies). The review's own F1 issue text says this.
   - "Teardown keeps a merge task's branch on origin, or the local one when it was never pushed, until another branch or tag holds its commits" would be accurate.

I found no case that breaks the F2, F3 or F5 proposals.

Outside my lens and unverified: the remote-only sweep in `internal/fabriccore/remotewarp.go` still sets `LandedOn` to origin's default branch for any branch, merge-task names included.

Throwaway repositories created: none.

Tool calls:
- `grep` on `ReadOriginFor` in `internal/fabricengine/origin*.go`: my context lacked how it answers for a pair that is gone.
