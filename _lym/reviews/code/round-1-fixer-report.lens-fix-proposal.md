```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposed changes that the fixer applied.

1. **MEDIUM. F3: the `IsRunStatus` early return in `workWaits` (`internal/boardengine/goalround.go`), and "A task that runs always holds the evaluation back, parked or not" (goal spec).**
   A run status is not only a task that is running. A run that is blocked, paused or parked at a wait keeps a `state · producer` status (`runlock.go`: "The state half is display only"), and `IsRunStatus` is true for all of them.
   - Case: a must is `stuck`. The orch follows the goal policy, "Park only the entries that work towards that check until they answer; all other work goes on", and that task's run has halted as `blocked · …`. `workWaits` returns true for it, so no evaluation is ever filed, and the project stands until its hours run out.
   - The same applies to a run waiting on an open operator step.
   - Before the fix both held "only that part". The review's own Rejected section cites that rule to keep parked and operator-step entries from holding evaluations.
   - A possible narrowing is to hold only for a status whose state half is running. `runlock.go` calls that half display only, so this needs a decision. Otherwise the doc and spec should at least say that a halted run holds the evaluation too.

2. **LOW. F4: `since = latest.filedAt()`.**
   A run that starts after the filing but lands before the evaluation's branch is made is in the evaluated result, yet still counts as new. The next evaluation then tries the same result, so no check can go from failed to passed. It uses one of the budget's evaluations and counts towards the two that stall the work.
   The review's premise, "every run not in the evaluated branch starts after it", holds, but its converse does not. This needs a filed evaluation to wait for a slot or account while another task both starts and lands.

3. **LOW. F2: the line appended in `tellReachedBudget` (`reachedbudget.go`).**
   "write the final report" is sent again each time a further limit is reached, because `told.Limits` changes. Unlike drain step 1, which now says "unless it is filed already", this line has no such clause, so the orch can file a second `Final report: <slug>` note.

I found no breaking case for the other proposals I checked: F1, F5, F6, F7, F11, F13, F15, F16 and F17.

Tool calls (1 of 6):
- A grep of the `SetRunStatus`/`RunStatus` writers and the doc of `RunStatus`: my context held `IsRunStatus` but not which run states write such a status.

No throwaway repository was created.
