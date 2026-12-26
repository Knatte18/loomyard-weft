```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed.

**Findings**

1. **MEDIUM. A done project's budget holds tasks, but nobody is told.**
   - **Changed text:** `goalbudget.go` `StartRefusal`, the sentence "A done project's budget still holds the tasks left in it." in `board-policy-goal-spec.md`, and the `budgetReached` case in `starts.go` `firstPassExited`.
   - **Input:** `game` is approved at 10 h, marked done with a released member `one`, and the hour limit passes afterwards.
   - **Trace:** `DobbyTasks` gives the task `BudgetReached` through `StartRefusal`. It gives the project view a value only under `if task.GoalStands()` (`internal/battencli/dobbyreads.go:853`), which is false once the project is done.
   - **Result:** `tellReachedBudgets` sends no orch notice and files no user note, and it closes any budget note already open. `heldByEntry` still holds the task. `firstPassExited` also drops its refused-start notice on the grounds that "the budget is told on its own", which does not hold here.
   - **Contradiction:** the same spec section says "The orch and the operator are told which limit it was."
   - **No test:** nothing in the fix covers the telling for a done project. `ADoneProjectStillHoldsItsTasks` checks only the refusal.

I found no other correctness defect in these paths:
- `checkReplayedApproval` with either side approving, a withdrawn approval, and an earlier local approval that was refused.
- `dropStaleAcceptances` from both the replay and `keepGoalFacts`.
- The fence tracking in `bodySection`.
- The nested-project walk and counting.
- The `replayfiles.go` move.
- The triage prompt's `lym board goal <slug>` step.

The new tests failed under the fixer's breaks, as the gate output shows.

Tool calls: none. No throwaway repository was created.
