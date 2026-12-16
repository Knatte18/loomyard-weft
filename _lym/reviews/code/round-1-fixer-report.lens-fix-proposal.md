```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals the fixer carried out as proposed (lens fix-proposal).

**MEDIUM: F1 as proposed adds a refusal whose way forward cannot be followed.**
- **Changed text:** `internal/battencli/readopt.go`, where `Add` now passes `OriginBranch`, and `internal/fabricengine/add.go` `readBranches`.
- **Case:** a review pair's worktree is gone, both local branches stand, and origin no longer has the reviewed branch (the author merged and deleted it, possibly with the pull request still open).
- **What happens:** with `OriginBranch` set, `FromOrigin` is true and the origin tip is empty. `addStop` (`internal/fabriccore/add.go`, `facts.FromOrigin && facts.CodeAdoptTip == ""`) returns `AddRefusalOriginBranchMissing`, although the local code branch exists. Before the fix, an adopt-only add re-made the pair over that local branch.
- **Why it sticks:** `ErrOriginBranchMissing` is not in `readoptPermanent`, so every `lym batten run` refuses as transient. The text says "push the branch to origin or name one origin holds, then run the command again". A resume can name no branch, pushing another author's deleted branch back is not the operator's step, and the cancel that does settle it is never named.
- **Contrast:** when the local code branch is gone too, the stop is `ErrNotLive`, which does name the cancel.

**LOW: F7 as proposed leaves the author's records branch reachable after an add killed early.**
- **Changed text:** `internal/fabricengine/cleanup.go` `recordsBranchIsReview`, and the new bullet in `pattern/PATTERN-pair-remote.md`.
- **Case:** an add over `OriginBranch` is killed after the records fork and before the origin record is committed, and both worktrees are then removed by hand.
- **What happens:** the local records branch holds no record, so it reads as not a review. `lym fabric cleanup --apply --remote` then archives and deletes origin's branch of that name, which is the author's.
- **Why the code allows it:** this is the killed-add state F6 guards with `pairteardown.IsReview`, but the sweep asks only the branch's own record. The run's new review record, keyed by `orphan.Slug`, would answer here.

I found no further breakage in the other proposals I challenged.
- **F9 after a killed add:** `PairComplete` requires the origin record, so `Worktree-Create` refuses that pair and it never reaches the landing rows with `sampler.land` on.
- **F7 on older records branches:** `TreeAnchor` falls back when a branch has no marker, so the new read does not strand them.

Tool calls (2 of 6):
- grep of `RunCommitsAhead` callers, `PairComplete` and `TreeAnchor`: none of these bodies or callers were in context.
- read of `takeSnapshot` and `SnapshotUncommitted`: F8's forced-removal snapshot depends on their refusal paths, which were not in context.

No throwaway repository was created.
