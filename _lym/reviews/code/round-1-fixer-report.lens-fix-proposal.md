```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F1 and F2 (lens fix-proposal).

**F1, `ConflictedFiles`: `--ignore-submodules=none` on a worktree diff (LOW).**
- Changed text: `internal/gitrepo/merge.go`, `ConflictedFiles` now runs `diff --name-only --ignore-submodules=none --diff-filter=U -z`.
- The review marked this site "unverified" and told the fixer to check it on a scratch repository first. The fixer added the flag without that check.
- Unlike the `--cached` probes, this diff compares the index with the working tree. `=none` makes git inspect every submodule's work tree for dirt, which is the entry into submodules that `submodule.recurse=false` and `diff.ignoreSubmodules=all` exist to prevent.
- `--diff-filter=U` selects only unmerged entries, and a gitlink conflict is an unmerged index entry that should show without the flag. So the flag is probably unnecessary here and costs a submodule scan on every conflict probe.
- Evidence: reasoning from git semantics only. I ran no scratch check, and neither did the fixer. Dropping the flag from this one site, after a scratch check that a conflicted gitlink still lists, is the safer change.

**Other sites (no findings).**
- `NewPathsIn`: `diff --cached --diff-filter=A` is index versus HEAD, so the flag does not enter a submodule. The added gitlink now counts as a new path. That is correct, and I found no caller it would break.
- `StagedPaths` and `PathsBetween`: both now list gitlinks. This matches the F1 intent that lym's own change decisions see gitlinks. Both are `--cached` or tree-to-tree comparisons, so neither enters a submodule.
- `reset.go`: the flag sits before the `HEAD` revision argument, so it parses correctly.
- `StageAndCommit`: the flag sits before `--`, so the pathspec is unaffected.

**F1 test row (no finding).**
- The new step `StageAllAndCommit commits a staged submodule bump` leaves a committed gitlink `sub` with an empty directory. The `tier 1` gitrepo run passed with every later step in the same repository, so I found no breakage.
- It covers only `StageAllAndCommit`, not the merge, `CommitEmpty` or reset sites. That is acceptable under the rubric's test-economy rule.

**F2 (no finding).**
- The added `submodule.active=.` is needed. Without it `grep` never recurses and the test passed with the key broken, so the fixer's red-check caught a real gap.
- The assertion `ExitCode == 1` also holds when `grep` finds no match for any other reason. The only other match source in `work` is `.gitmodules`, which contains no `2`.

Throwaway repositories created: none.

Further tool calls: none. My context already held every file I judged.
