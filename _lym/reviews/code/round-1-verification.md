---
round: 1
entries:
  - key: reached-goal-does-not-end-work
    status: closed
    finding: F1
    reason: "9e525bb16, with 92042fd46 and b83283c8c: RoundOf sets GoalRound.Reached, goalWorkOf ends the work on it, tellReachedBudgets skips it and closes a standing note, judgeGoal refuses a reached goal, and the named docs and TestStartReady_ReachedBudget cover it"
---
