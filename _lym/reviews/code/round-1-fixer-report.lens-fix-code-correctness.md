```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (commit `4874ecea6`).

1. **MEDIUM** — `lymcwd.ResolveForCleanup` doc ("No new files belong under such a Location") and `Teardown.taskLocation`.
   - The code does not hold that bound. `taskLocation` now hands the root-anchored Location to teardown code that writes under it.
   - The fixer's own diagnosis run showed this: `lym fabric remove half` without `--force` left `?? .lym/` in the half-made worktree and then refused it as "uncommitted changes". `git status` was clean before the call.
   - Either the writes are suppressed for a half-made pair, or the doc and the report say that removal writes `.lym/` at the root and so needs `--force`.
   - The write probably predates this branch, since the merge base also anchored such a pair at `"."`. I did not run it there.

2. **LOW** — the sibling-missing refusal in `madeWorktreeAnchorRel` ("a worktree whose creation died is removed with `lym fabric remove --force <name>`").
   - The same branch fires for a finished pair whose records sibling was later deleted by hand.
   - `--force` then discards that worktree's uncommitted code, although `lym fabric reconcile` is the way the code elsewhere restores a records worktree (`beamDescribeFacts`: "run `lym fabric reconcile` to restore its records worktree").
   - The message offers no reconcile option.

I found no wrong result in the other changed branches: the Bolt and `-weft` exemptions, `NamedWorktreeForWrite`, `CodeWorktrees`, `PairCompleteAt` and `taskWorktreeComplete`. The `taskWorktreeComplete` half-made branch has no test.

No tool calls made, and no throwaway repositories created.
