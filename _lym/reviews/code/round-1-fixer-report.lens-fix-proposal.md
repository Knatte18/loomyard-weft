```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were carried out as proposed. I built these cases from code already in context.

1. **MEDIUM** (F4), `internal/boardengine/goalbudget.go` `StartRefusal` against `internal/boardcli/goal.go:95-101`: a done project at its limit refuses its tasks, but `lym board goal <project>` prints `"reached": []`.
   - Case: the game project is approved, at 30 of 30 runs and marked done, with one released task left. `StartRefusal` uses `usedUpLimits`, so the start is refused and names project `game`.
   - `printGoal` calls `ReachedLimits(project, now)`, which returns nil because `GoalStands()` is false for a done project.
   - The command's help says `"reached" names each limit that is used up`, so it contradicts the refusal and the `beam status` line.
   - `lym board goal <task>` also answers that the task "stands under no approved goal", although that project's budget holds it.

2. **MEDIUM** (F4 with F8), `contracts/specs/board-policy-goal-spec.md` budget section, and `internal/dobbyengine/starts.go` `budgetReached` with its comment: nobody is told of a limit that a done project's budget reaches.
   - `dobbyreads.go` (about line 853) sets a project's `BudgetReached` only when `task.GoalStands()`, so `tellReachedBudgets` never tells a done project's budget. It also closes an already filed operator note once the project is done.
   - Case: a project is done at hour 10 of 24, with a task still released. At hour 24 the dobby holds that task, with no orch notice and no user note. A project that is already done never gets either one.
   - The spec now says a done project's budget still holds its tasks, directly beside "The orch and the operator are told which limit it was".
   - The new `firstPassExited` comment says the start record is cleared "since the budget is told on its own". That is false for a done project, and the refused-start notice that would have shown the hold is now suppressed.

3. **LOW** (F4), `contracts/specs/board-policy-goal-spec.md`: the new sentence "A done project's budget still holds the tasks left in it." sits uneasily with the unchanged "The approval ends when the operator withdraws it or the project is done." The budget outlives the approval, and the spec does not say so where it states when the approval ends.

No other finding in F2, F3, F5, F6, F7 or F9 to F13.

Tool calls: none.
