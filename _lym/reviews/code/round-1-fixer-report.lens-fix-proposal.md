```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (lens `fix-proposal`).

**1. MEDIUM: F4's removal of the merge advice is wrong where the branch still lacks the baseline landing**

Changed text:
- `loomshed/verifygate.go`: the `!mayMerge` and `merged && !moved` clearing of `BudgetBaselinesBehind`.
- The same pattern in `websterengine/verifygate.go` (`failBudget`) and `weaverengine/verify.go` (`haltOnBudget`).
- The note in `verifytree/parentmerge.go`, "which holds the landings that set the cost baselines the branch lacked".

Evidence:
- A package is "behind" when HEAD lacks a commit that the local parent branch holds. `gatecli/ratchet.go:367-377` calls `fabricengine.BranchContainsAt(worktree, origin.ParentBranch, commit)`, which resolves the local ref.
- The merge takes the parent's upstream tip and never an owed local tip (`parentMergeTip` with `takeOwedLocal` false; `ParentAhead` returns `tips.Upstream`).

Concrete case:
- The landing that lowered the baseline is on the local parent but not yet pushed (an owed push, or any local-ahead parent).
- The merge either moves HEAD without that landing or is already up to date.
- The second run still sets `BudgetBaselinesBehind`. The gate clears it, says the tip "holds the landings", and tells the writer to cut tests or raise the baseline for a finding that is not the change's own.
- On the unchanged-tree path it says "the findings stand on the parent's own baselines", which is also false.

Why the proposal itself is at fault:
- Each run computes `behind` afresh. If the merge did bring the landing, the second result has nothing to clear.
- So clearing on the second arrival has an effect only when the advice to merge is still true. It also contradicts the quoted log tail and budget lines, which still say to merge the parent first.
- All three new tests use a fixed budget line that stays "behind" after the merge, so they pin the wrong output.

**2. LOW: F3's way forward also removes an unrelated pause**

- Changed text: the paused-wait reason in `landingshed/parentmerge.go`, `run "lym loom pause --clear"`.
- `shedverbs/pause.go` (`applyPauseConditions`) clears both `PauseBefore` and `PauseAfter`, with their labels.
- An operator who also set `pause --before <row>` loses it by following the message, and the reason does not say so.

**3. LOW: F7's doc comment is stale again after F1**

- Changed text: the `Env.Landing` doc in `shedrecipe/recipe.go`, which names the landing rows and the verify gate entry as its readers.
- The Webster and Weaver entries now also read it, through `parentMergeOf(env.Landing, …)` in `entries_simple.go` and `entries_weaver.go`.

No other findings for F2, F5 or F6. No throwaway repositories created.

Tool calls:
- grep for `BaselinesBehind` in the gate packages: my context lacked how "behind" is computed.
- grep of `gatecli/budget.go` around `findingPackages`: it showed that `LackedCommit` drives `behind`.
- grep for `LackedCommit`: to find where it is set.
- grep of `BranchContainsAt` and `lackedBaselineCommit`: to see which parent ref is checked.
