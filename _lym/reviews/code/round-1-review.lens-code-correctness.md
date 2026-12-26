```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code the diff changes (lens code-correctness), read-only.

## List: function or branch, case run, result

**`goalevaluation.go`**
- `StandingOf`:
  - No evaluations gives not reached. Correct.
  - A body that states no goal returns an error. Correct.
  - An accepted should that failed gives reached. Correct.
- `standingOfCheck`:
  - pass, fail, fail stays regressed. Correct.
  - fail, not tried, fail is not stuck. Correct.
  - A reworded check reads as not answered. Correct.
- `stalled` and `progressed`:
  - 0, 2 and 3 evaluations. Correct.
  - pass, not tried, pass is no progress. Correct.
- `String`, `rank`, `met`: an accepted should that regressed sorts first and is skipped in the text. Correct.
- `evaluationsSinceApproval`, `LatestEvaluation`: nil, and an evaluation from before the approval. Correct.
- `RecordEvaluation`:
  - Empty slug, an entry that is no evaluation, and no standing goal are all refused with nothing written. Correct.
  - A second call replaces the first answers in the store. Correct, but see finding 4.
- `answersOf`: empty list, unknown id, answered twice, blank evidence. Correct.
- `findingsOf`, `joinGoalEvaluations`: nil on either side, and the same slug on both. Correct.
- `checkGoalNeed`, `WaitsForGoal`, `WaitingNotes`: empty mark, done note, no approval. Correct.
- `checkWaitingNotes`:
  - Operator, promote, merge, and plain removal (zero `mergeResult`). Correct.
  - A recurring note is not caught. **Finding 5.**

**`goalround.go`**
- `GoalWorkGoes`: zero project, reached, stalled, body that does not parse. Correct.
- `newSinceEvaluation`:
  - No evaluation yet, and a check added since. Correct.
  - A run that started between the evaluation's filing and its start. **Finding 2.**
- `startOf`: no counted start falls back to the answer time. Correct as documented.
- `workWaits`, `waitsForOperator`:
  - Draft, done, and a needed `user` note. Correct.
  - A running entry that is parked. **Finding 1.**
  - The goal project itself parked. **Finding 3.**
- `FileEvaluation`: project missing, not due, slug taken (writes nothing, tried again the next minute). Correct. Refused filing under a park: **finding 3**.
- `evaluationSlug`, `evaluationBody`: over-long slug, cut ending in a dash, no findings. Correct.

**`goalbudget.go`, `goalapproval.go`**
- `UsedUpLimits`: nil budget, and a stall together with a used-up limit. Correct.
- `UsedUpLimits` on a reached goal: **finding 6**.
- `ReachedWayForward`, `LiftLimitsStep`: with and without a stall. Correct.
- `normalizeGoalFields`: a promoted note loses its mark. Correct. `goal_need` given on a task: **finding 7**.
- `keepGoalFacts`, `ApproveGoal`, `cloneTasks`, and the `goal_evaluations` and `goal_need` replay rows. Correct.

**Dobby and its readers**
- `tellEvaluations`, `tellEvaluation`: no evaluation, state that does not read, and a failed notice (nothing recorded, tried again). Correct. Replaced answers: **finding 4**.
- `fileEvaluations`: nil seam, not due, failed call (tried again). Correct.
- `covered`, `sweepCandidates`, `StartLeavesOut` with `WaitsForGoal`. Correct.
- `DobbyTasks` round read, `hubFileEvaluation` (`OpenHub` sets no strand name, so the write counts as the operator's), `driverRunMatcher`. Correct.

**CLI and pawl**
- `decodeAnswerGoal`: `null`, a null element, an unknown key at either level, a wrong type. Correct.
- `answerGoalCommand`: no argument, and a refused write. Correct.
- `printGoal`: unapproved project, note, task under no goal. Correct.
- `WorkRemains`: a read error, a blocker, no blocker. Correct.
- `goalWorkGoes`, `selfDrivenGoalRuns`, `boardEntry`: missing entry, and a failed read. Correct.

## Findings

**1. MEDIUM, design. `internal/boardengine/goalround.go`, `workWaits`.**
An evaluation can be filed while a task of the project is still running.
- The loop skips a parked entry, or one that waits on an operator step, without looking at its run status.
- A park is accepted on a running entry, because the run lock does not compare `Parked`.
- Case: `build` is running, the orch parks it or its subproject, and an earlier task has run. `workWaits` is false, so `RoundOf` is due and the evaluation tries a branch without `build`.
- The entry asks for "When no task runs or waits in the goal project".
- Fix: count an entry with a run status as waiting before the park and operator-step exceptions.
- Evidence: `goalround.go` `workWaits` (diff piece 008, lines 331-350); `runlock.go` scope comment ("Nor are … Parked", piece 008, line 511).

**2. MEDIUM, design. `internal/boardengine/goalround.go`, `newSinceEvaluation` and `startOf`.**
Work that starts before the evaluation starts, but lands after it, never makes a new evaluation due.
- A run counts as new only when its start is not before the evaluation's start. Filing is also separate from starting.
- Case: the evaluation is filed at 10:00 and waits for an account or slot. Task X is released and starts at 10:02, and the evaluation starts at 10:03 on a branch without X. X lands at 10:30.
- X's start is before the evaluation's, so nothing is new. With no other run, no evaluation follows and the goal stays unreached.
- Fix: also count a run that had not landed when the evaluation started, or hold the evaluation's start while another member runs.
- Evidence: `goalround.go` `newSinceEvaluation`, `startOf` (piece 008, lines 291-326); start order and account refusal in `internal/dobbyengine/starts.go` `startReady`.

**3. LOW, design. `internal/boardengine/goalround.go`, `RoundOf` and `FileEvaluation`.**
A parked goal project reads as due for an evaluation, and the filing is then refused on every tick.
- `Parks.Of` returns the project's park for each member, so `workWaits` is false and `Due` is true.
- `FileEvaluation` then releases a task under a parked project, which `checkParkedReleases` refuses.
- The dobby takes the write lock and fails on each tick, and logs a filing failure for an intended hold.
- Fix: no evaluation is due while the project stands under a park.
- Evidence: `park.go` `Of` and `checkParkedReleases`; `queue.go:103` `releases`; `dobbyengine/goalevaluation.go` `fileEvaluations`.

**4. LOW, design. `internal/dobbyengine/goalevaluation.go`, `tellEvaluation`.**
Corrected answers are never told to the orch.
- `answer-goal` lets a run replace its first answers, but `EvaluationsTold` holds only the evaluation's slug.
- Case: the first answers fail M1, a tick tells that, and the run then corrects M1 to passed. The orch keeps the wrong result.
- Fix: key the memory on the answers' time as well, or tell the result once the evaluation is done.
- Evidence: piece 009, lines 90-110; `RecordEvaluation` doc, "A second call from the same run replaces its first answers".

**5. LOW, design. `internal/boardengine/goalevaluation.go`, `checkWaitingNotes`.**
A recurring note marked `can_wait` still files tasks before the goal is reached.
- `fileRecurringTask` creates a new task and leaves the note a note, so the guard sees no change of kind. `recurDue` does not read `goal_need`.
- Fix: owe no recurring task while the note waits for the goal.
- Evidence: `recur.go` `recurDue`, `fileRecurringTask`; piece 007, lines 616-647.

**6. LOW, design. `internal/boardengine/goalbudget.go`, `UsedUpLimits`.**
A reached goal is still reported as stopped by its budget.
- Case: the goal is reached on the last allowed evaluation, or `hours` runs out while the work waits for the operator's approval.
- `BudgetReached` is set, so the orch is told to have the limit raised, and the operator gets a user note asking the same.
- Before this diff no code knew that a goal was reached. `StandingOf` is now read in this very function.
- Fix: word the notice and the note for a reached goal, or send neither.
- Evidence: piece 007, lines 205-220; `reachedbudget.go` `tellReachedBudgets`, `budgetNote`.

**7. LOW, design. `internal/boardengine/goalapproval.go`, `normalizeGoalFields`.**
`goal_need` set on a task or project is dropped silently, and the write reports success.
- The store comment says the key is "accepted on a note alone", and the `evaluation` key beside it is refused on the wrong kind.
- Clearing the mark on a promotion is right; the fault is only a payload that sets the key on an entry that is no note.
- Evidence: piece 007, lines 132-141; piece 008, line 536.

## Tool calls
1. Searched for `LabelResearch`, `OpenHub`, the vocabulary functions and `StrandName`: my context lacked which strand name the dobby's filing write carries.
2. Read the `runprofile` reconcile notes and `RunHolds`/`checkRunLocks`: my context lacked whether existing hubs gain the new profile and whether a running beam blocks the answer write.
3. Read the board template's types, the label check, `reviewtask` fields and `releases`: my context lacked whether `research` is a shipped label and when a filing counts as a release.

I created no throwaway repository.
