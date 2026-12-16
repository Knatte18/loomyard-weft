```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (fix-code-correctness).

**MEDIUM: `recordsBranchIsReview` and the set-aside wiring in `internal/fabricengine/cleanup.go` (F7) have no test.**
- The only new row is in `fabriccore`, and it sets `SetAsideTag` by hand.
- If `readUnderLock` never sets the tag (wrong record path, `review` read as false, or the block removed), every test still passes. `lym fabric cleanup --apply --remote` then archives and deletes the author's records branch on origin, which is the defect F7 names.
- No red-check covered the engine half.
- A review row in the existing cleanup flow of `broadflows_test.go` would close it: add a review pair, remove both worktrees, keep the local records branch, sweep with `remote`, and compare the refs of the records origin.

**MEDIUM: the readopt `Add` (F1) can now refuse with an error that `readoptPermanent` does not know.**
- The case is a review whose task worktree is gone, whose local code branch is still there, and whose branch the author has deleted on origin (the usual state after a merge).
- `OriginBranch` sets `FromOrigin`. `CodeAdoptTip` is empty, so `addStop` (`fabriccore/add.go`) returns `AddRefusalOriginBranchMissing`. Before the fix, the local branch was adopted.
- `*ErrOriginBranchMissing` is not in `readoptPermanent` (`readoptstop.go`), so there is no failed stop and no notice. Every resume fails with "push the branch to origin or name one origin holds … re-run lym batten run", and a re-made pair takes no other branch name.
- The way forward that works, `lym batten cancel <slug> --remove`, is never named. It belongs with the review `ErrNotLive` branch in `readoptWayForward`.
- With the local code branch also gone, the refusal is `ErrNotLive` and is handled correctly.

**LOW: the doc comment of `teardownPushSeams` (F10) says a review pair "never reads level".**
`level` returns `true` through `pushesOff()` before it reaches the `IsReviewPair` check, so with git or pushes off a review pair does read level and the row removes it. The order is older than this fix, but the new sentence claims more than the code does.

I created no throwaway repository.

Tool calls (1 of 6):
- One Bash call: read `takeSnapshot` and grepped the setting lookups and `loomrecipe.New` callers. My context had neither the snapshot step nor the other places that evaluate entry gates, and I found no defect in either.
