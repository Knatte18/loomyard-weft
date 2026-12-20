```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fix carried out as proposed (the fix-proposal lens).

**F1 · MEDIUM · `internal/gatecli/tierrun.go` (the F9 guard `result.strayLine != ""` and its comment), commit f0b46edd7**

F9's premise is false. The fix adds an unreachable guard and a comment describing a path that does not exist.

- Farm attempts never reach `runTierChecked`. `runFarm` calls `runFarmAttempt` directly (`farmroute.go:336`, and `:471` for the budget re-run) and reports that result.
- `runTierChecked` is reached only from `runTier` (`tierrun.go:190`) and `localExecutor.attempt` (`executor.go:22`). No non-test code assigns `e.executor`, so `attempter()` always returns `localExecutor`.
- Its `result` comes from `runTierCommands` or `runTierCopies`, and neither sets `strayLine`. The only writers are `farmattempt.go:751` and `tierrun.go:236`, which is after the guard.
- So `result.strayLine` is always empty on entry. The new comment, "A farm attempt holds one when its farm reported stray files, some of which may have come back to the worktree", states a behaviour the code does not have. No second stray line can ever be added for a farm run.
- The older `line == result.strayLine` comparison (from 63f35aaae, the change under review) was dead for the same reason.
- The right disposition is to dispute F9 as `premise false` and undo the commit's change, together with the dead comparison and its two comment lines.
- `_lym/landing/summary.md`, under "Stray files come back too", makes the same false claim: "The caller's own stray check after the tier then sees it and gives the same line the farm gave. `runTierChecked` skips a line equal to the result's `strayLine`". The F5/F6 edit of that file should correct it.

No findings on the other proposals carried out as proposed (F1, F2, F4, F7, F10).

Calls made:
1. grep of `runTierChecked`, `runFarm*` and `strayLine` in `internal/gatecli`: the callers were not in context.
2. Spans of `farmroute.go` and `budget.go`: how a farm result is rerun or merged was not in context.
3. grep for stray-listing and executor call sites, spans of `executor.go`, `tierrun.go` and `farmroute.go`, and `git log -S result.strayLine`: whether a farm result can reach the local check was not in context.
4. grep of `attempter()`, `executor` assignments and `runTierCommands` callers: needed to rule out another executor.

No throwaway repositories created.
