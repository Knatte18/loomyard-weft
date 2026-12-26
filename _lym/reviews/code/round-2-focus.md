---
round: 2
focus:
  - "In internal/boardengine/goalview.go, goalStateText builds a goal project's mark. Check it against every case where Goals.StartRefusal in internal/boardengine/goalbudget.go refuses a start, approved goal projects above the project included (approvedAbove): does the mark say the goal is stopped, and by what, in each, and are all callers of goalViewOf and goalStateText (internal/boardengine/render.go, view.go, brieftask.go) given what they need for it?"
  - "In the same function, check what the mark says while the last run or evaluation a limit allows is still working (countGoalRun counts at the start, and UsedUpLimits lists a limit once use equals it), and whether it agrees with what tellReachedBudget in internal/dobbyengine/reachedbudget.go says for that state."
---

The first question is where the gating finding of this round lies.
