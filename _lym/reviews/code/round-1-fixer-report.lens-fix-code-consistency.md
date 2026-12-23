```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the fix change set for agreement with its sibling code, tests and docs.

Sets left unchecked: none.

1. MEDIUM: `_lym/landing/summary.md`, the new bullet "Teardown keeps the branch, locally and on origin, until another ref holds its commits."
   - The claim is false locally for a pushed branch.
   - `checkUnlandedWork` (`internal/fabricengine/destroy.go:705-714`) counts every remote-tracking ref as a holder (`gitrepo.RemoteBranches`, with no exception for the branch's own copy), so the local branch is still deleted and only origin keeps the commits.
   - The review's F1 issue text says so too.
   - The same wording in the F1 commit subject and the `removalTaskBranch` comment ("kept unless its commits are on another ref") is literally true only because the own origin copy counts as "another ref".

2. LOW: `internal/landingshed/deps.go:319-320`, a sibling of F5 left as it was.
   - It says "emptyDiff reports that the landing changed no code path against the parent head… None of the run's work then reached the parent branch."
   - `landedDiffEmpty` (`finalize_record.go:61`) passes false for a merge task that made a commit and changed no path.
   - F5 reworded only the `LandedCommit.EmptyDiff` twin in `internal/shedrun/landed.go`.

3. LOW: `internal/fabricengine/destroy.go:433`, `:458` and `:465`, a sibling of F1.
   - All three say `parentBranch` is "empty when the pair has no origin record".
   - It is now also empty for a branch that lands by ancestry (`removal.go` `landedOn()`, `teardownchild.go`).

4. LOW: `internal/landingshed/finalize_queue.go`, `ownLandingCommit` docstring, "A commit the task made after a merge-in moves the kept tip to a tip that holds what the merge-in brought."
   - A commit alone moves nothing. `keepTaskTip` moves the tip only at the next merge-in (`landingrecord.go:39-66`).
   - The sentence also leaves out the consequence F2 asked to have stated: after that move, the run's own landing can still be taken for an earlier run's.

Outside the fix's own lines, unverified: F1 now leaves a merge task's branch on origin after its pair is gone. The remote-only sweep (`internal/fabriccore/remotewarp.go:205`) still compares such a branch by tree against the default branch, not the beam. It could delete it when the default branch already holds the beam's content.

Tool calls:
1. Grep for `EmptyDiff`, `NewestLanding`, `true_merge` and related doc wording across the repo: my context had no repo-wide search of docs and specs.
2. Grep of `destroy.go` for the dirtiness constructors' comments: only the check functions were in context.
3. Grep of `deps.go` field docs and `landedDiffEmpty`: neither file's text was in context.

No throwaway repository created.
