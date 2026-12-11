```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code through the fix-code-correctness lens.

No findings.

- **Probes:** `--ignore-submodules=none` sits before `--` or the revision arguments at every changed site, so each is valid git syntax. The sites are `mergeWithoutCommit`, `ConflictedFiles`, `StageAndCommit`, `NewPathsIn`, `CommitEmpty`, `StageAllAndCommit`, the `CherryPick` probe, `PathsBetween` and `StagedPaths`. The gate passed 477 of 477 tier-1 tests in `./internal/gitrepo` and `./internal/gitexec`.
- **Staged gitlink bump:** I traced a bump with `StageAllAndCommit`. The `--cached` probe now exits 1, so it reaches `commit` and returns `committed=true`. The same holds for `mergeWithoutCommit`, where a squash of a bump now classifies as `MergeStaged`.
- **Side effect:** `ConflictedFiles` is a worktree diff rather than `--cached`, so `none` makes git look at submodule worktrees there. The `--diff-filter=U` filter keeps the result the same, and only cost could change.
- **Added tests:** the `StageAllAndCommit` submodule step failed with the flag removed, as the parent's own red-check showed. The grep row in `TestRun_EntersNoRepositoryTheCallDoesNotName` failed with `submodule.recurse=true` in `confine.go`. Adding `submodule.active` made the row bite, and the key was restored.
- **Test leftovers:** the gitlink step leaves an empty `sub` directory and a committed gitlink in the shared repository. The later steps in `TestCommitAndReadPrimitives` still passed.

Tool calls made: none. My context already held every changed file.
