```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the correctness of the code the fix changed: two findings, from reading alone (no tool calls, no repositories created).

1. **MEDIUM**: a closed operator step brings no new evaluation when an earlier evaluation filed it.
   - **Changed text:** `operatorStepTaken` in `internal/boardengine/goalround.go`, the new `not tried` bullet in `board-policy-evaluation-spec.md`, and "Closing the note done brings a new evaluation" in `board-policy-goal-spec.md`.
   - **Case:** evaluation 1 files `user` step A as `needed`. Other work runs while A is open, which is allowed because an open step holds nothing back, so evaluation 2 is filed and answers the check `not tried` again.
   - **What goes wrong:** if evaluation 2 sees that A already covers the step, or upserts A's slug, A's `filed_by` stays evaluation 1. `stampFiledBy` stamps only new notes.
     `operatorStepTaken` requires `entry.FiledBy == evaluation.Slug`, where the evaluation is the latest one. Closing A then makes nothing due, and the project stands still, which is F5's defect.
   - **The other branch:** if evaluation 2 instead files a duplicate B, the operator closing A also does nothing.
   - **Test coverage:** `TestEvaluationRounds` closes only a step the latest evaluation filed (`cable`).

2. **LOW**: the appended final-report instruction also reaches a done project.
   - **Changed text:** `tellReachedBudget` in `internal/dobbyengine/reachedbudget.go`, the line `line += "; once the running tasks have landed, write the final report ..."`.
   - **Case:** a done project whose budget still holds a released task has `BudgetReached` and `GoalBeam` set from the `holding` pass in `dobbyreads.go`, with `GoalStands` false and a zero `Round`.
   - **What goes wrong:** its orch is told to write a goal's final report although the approval has ended with the project. `Round.Reached` does not skip it, because `Round` is read only for a standing goal.
