```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (lens fix-code-consistency).

**Sets left unchecked:** F1, F2 and F7 searches were not rerun (checked from context only). F9 and F13 name single sites. F4/F5, F6/F10 and F8/F12 were rerun.

**Findings**

1. **MEDIUM**: the F4 change in `goalbudget.go` (`approvedAbove` / `usedUpLimits` cover done projects); the `firstPassExited` docstring and `budgetReached` case in `dobbyengine/starts.go`; the spec's new line "A done project's budget still holds the tasks left in it."
   - A hold by a done project's budget is never told to the orch or the operator.
   - `internal/battencli/dobbyreads.go:853` gives a project view its `BudgetReached` only `if task.GoalStands()`, so `tellReachedBudgets` skips a done project and closes any note it had filed.
   - The member task is still held through `StartRefusal`. The new `budgetReached` case then clears the start record with no notice, "since the budget is told on its own", which is false here.
   - The `hours` limit can first be reached after the project is done, so no one is ever told. The spec says "The orch and the operator are told which limit it was."

2. **MEDIUM**: `ClaimRunStart`'s docstring, `internal/boardengine/board.go:569-570`, was left as it was.
   - It says "A task under a project's approved goal is counted on that project as one start" and is left unclaimed "once the project's budget has reached a limit".
   - The code now counts on, and holds by, every project above the task with an approved goal, done or not.
   - F5 asked for the docstrings that name one project to be updated.

3. **LOW**: `lym board goal` (`internal/boardcli/goal.go:98`) disagrees with the new hold on a done project.
   - It builds `reached` from `ReachedLimits`, which returns nothing for a done project, so it prints `"reached": []` while that project's budget refuses its member tasks.
   - Its help says `"reached" names each limit that is used up`.
   - For such a task, `lym board goal <task>` answers "stands under no approved goal".

4. **LOW**: `internal/boardengine/doc.go:588` still says "A task labelled feature is never released." in the triage strand's section.
   - It is a twin of F6 and F10 that was left unchanged.
   - `internal/boardengine/triageguard.go:235` releases such a task under an approved goal.

5. **LOW**: several texts still say the hold is by the task's own approved goal, singular and standing. An outer or done project's budget now holds it too.
   - `internal/dobbyengine/starts.go:75-76`: "For a released task it is the goal the task stands under".
   - `internal/dobbyengine/view.go:83`: "the budget of the task's approved goal".
   - `internal/beamcli/doc.go:206`, the text F12 added: "a reached budget of its approved goal".
   - `internal/dobbyengine/doc.go:108`: "a reached budget of its approved goal".
   - `internal/battencli/startguard.go:61`: "the budget of the approved goal the slug stands under".

6. **LOW**: `contracts/specs/board-policy-goal-spec.md` now reads two ways.
   - The approval section says "The approval ends when the operator withdraws it or the project is done."
   - The new budget line says a done project's budget still holds its tasks, and `checkGoalChanges` and the budget both go on reading that approval.

Throwaway repositories: none created.

Tool calls (3 of 6):
- Grep for statements about releasing `feature` tasks: my context lacked the repo-wide set.
- Grep for approved-goal, budget and wait-list statements (two greps in the same batch, counted as calls 2 and 3): my context held only the files the findings named.
- Grep around `doc.go:588` and `board.go`'s `ClaimRunStart`, a fourth call: my context lacked both passages.

That makes 4 of 6.
