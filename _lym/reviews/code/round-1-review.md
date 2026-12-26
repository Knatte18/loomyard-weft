---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/dobbyengine/goalautonomy.go#goalWorkOf
    summary: "Reaching the goal ends nothing: auto stays on, so open notes still become tasks and run after the final report, and a limit used up later is still told as a stopped budget"
    fix: "Add a field `Reached bool` to `GoalRound` in internal/boardengine/goalround.go and set it in `RoundOf` from the `standing.Reached` it already reads. In `goalWorkOf`, before the BudgetReached case, return `goalWorkEnded` with the reason `the goal is reached` when `project.Round.Reached`; `recordGoalWork` then turns auto off once, as for a limit. In `tellReachedBudgets` (internal/dobbyengine/reachedbudget.go), skip a project whose `Round.Reached` is true, so neither the notice nor the user note asks to raise a limit for a reached goal, and a standing note is closed. Have `judgeGoal` in internal/beamcli/startgoal.go refuse a goal that `boardengine.StandingOf` reads as reached, its way forward naming a changed goal or a new approval. State the new end in the approval section of contracts/specs/board-policy-goal-spec.md, in the start-goal help, in the package doc of internal/dobbyengine and in docs/overview.md. Extend the auto-off case of TestStartReady_ReachedBudget in internal/dobbyengine/starts_test.go with a reached goal; do not add a test function."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/orchrole/role-beams.md#a-drained-beam
    summary: "At a limit the orch is not prompted for the final report: tasks the limit holds stay open members, so `[beam drained]` never posts, and the limit's notice does not mention the report"
    fix: "In `tellReachedBudget` (internal/dobbyengine/reachedbudget.go), end the orch's line with an instruction to write the final report `lym board policy goal` describes once the running tasks have landed. In role-beams.md, replace the sentence `For a project whose goal is approved, that is once the goal is reached or a limit has stopped the work.` with one that also says the line does not come while a task the limit holds, or a parked task, is still open, and that the report is then due on the limit's notice or on the evaluation's result line. Make the same correction in the drained-beam sentence of docs/overview.md. Leave `ReadBeamLandBlockers` as it is, since the landing refusal reads it too."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/goalround.go#workWaits
    summary: "A running task that is parked, or that reaches an open operator step, is skipped, so an evaluation is filed while a task of the project still runs"
    fix: "In the loop of `workWaits`, after the `work`/done/under check and before the park check, return true when `IsRunStatus(entry.Status)`. The exceptions for a park and an operator step then cover only entries that do not run. Update the doc comment. In TestEvaluationRounds, assert one `files(..., \"\")` step with a started task that is then parked."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/goalround.go#newSinceEvaluation
    summary: "A run that starts after the evaluation was filed but before the evaluation starts, and lands after it, never makes a new evaluation due, so its work can stay unevaluated"
    fix: "Measure from when the evaluation was filed, not from when it started. Add `Filed time.Time` with the JSON key `filed,omitzero` to `GoalEvaluation`, set it in `RecordEvaluation` from the `Created` of the evaluation's own entry in the store, and have `startOf` (renamed for what it now returns) return it, falling back to `At` when it is zero. With F3 fixed nothing runs at the filing, so every run not in the evaluated branch starts after it. Correct the doc comments, and move the start of `hole` in TestEvaluationRounds, or add one step there, so a run started between the filing and the evaluation's start makes the next one due."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/goalround.go#newSinceEvaluation
    summary: "A check answered `not tried` can leave the project standing still: the goal policy tells the orch what to do only for a failed check, and removing the obstacle starts no run, so no further evaluation comes before the hours limit"
    fix: "In contracts/specs/board-policy-evaluation-spec.md, have the evaluator file a note of type `user` marked `needed` for each check it answers `not tried` because of a step only the operator can take. In `newSinceEvaluation`, once evaluated, also return true when a done entry of g.bySlug is a user step (`isUserStep`), carries `GoalNeed` `needed`, has `FiledBy` equal to `latest.Slug` and stands under the project. The next evaluation becomes the latest, so one closed step gives one evaluation. In the list under `On that line:` of board-policy-goal-spec.md, say what the orch does for a check not tried. Put the case into TestEvaluationRounds. That the evaluator's note keeps its `goal_need` when it is closed done follows from `normalizeGoalFields`, which clears it only for an entry that is no note."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/boardengine/goalevaluation.go#RecordEvaluation
    summary: "An evaluator's note with no `goal_need` is accepted silently: it is left out of the findings later evaluations test, and it can become a task before the goal is reached"
    fix: "In `RecordEvaluation`, before the answers are stored, refuse while an open note of store.tasks has `FiledBy` equal to the evaluation's slug and an empty `GoalNeed`. Name the slugs, with the way forward to mark each with `lym board upsert` and `goal_need` `needed` or `can_wait`, and then answer again. Leave out notes of type `user`, unless F5's fix has the evaluator mark those too. Add the refusal to TestEvaluationRounds beside the others it lists."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/dobbyengine/goalevaluation.go#evaluatedHere
    summary: "Nothing checks which machine owns the project, so on a hub with several machines each prime's dobby can file its own evaluation of the same goal, under a slug that differs by the minute, and tell the result"
    fix: "In the `task.GoalStands()` branch of `DobbyTasks` (internal/battencli/dobbyreads.go), set `view.OwnedElsewhere` for the project from `owners.Effective(task.Slug, parents.Of)` and `boardengine.OwnedElsewhere`, as `readTaskPlacement` does, and have `evaluatedHere` leave out a project with `OwnedElsewhere` set. Update the field's doc comment on `TaskView`. Add a project owned elsewhere to the evaluation case in internal/dobbyengine/starts_test.go. Not verified: whether a non-owning machine's prime dobby is kept from the start step by some hold this review did not read; `heldByEntry` judging `OwnedElsewhere` per task there says it is not."
  - id: F8
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: contracts/specs/board-policy-goal-spec.md#how-the-program-is-tried
    summary: "The rule that the first task making the program runnable writes the verify skill does not reach the raddle agent or the triage agent, which make most of a goal project's tasks"
    fix: "Add one pointer to each text those agents read, restating no rule: in contracts/stencils/raddle/raddle-template-agent.md, among the rules on parts, and in contracts/specs/beam-triage-spec.md under `## Making a task`, say that under a project with an approved goal `lym board policy goal` says what the body of a task that makes the program runnable, or changes how it starts, asks for. Read the raddle stencil's list of permitted commands first and add the verb there if it has one; this review did not read that part."
  - id: F9
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/runprofile/template.yaml#evaluation
    summary: "That an evaluation changes no source file rests on its instruction alone, and with Code-Review off a commit it makes would land unreviewed"
    fix: "The parent chooses. Either accept the instruction as the only guard, since the evaluator is told to commit nothing; or have the run halt when its branch changes a path, as Dossier-File does through `DossierFileDeps.ChangedPaths` in internal/loomshed/dossierfile.go, which needs a new darn setting and a check on a row an evaluation runs, since Dossier-File runs only with `darn.dossier` on. Until the choice is made, leave the profile as it stands."
  - id: F10
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/goalevaluation.go#progressed
    summary: "A check that passes with no earlier tried answer counts as progress, while the board entry counts only a check that went from failed to passed"
    fix: "Return false instead of true when no earlier evaluation tried the check, so only an earlier `failed` followed by `passed` is progress. Reword the doc comment to match, and in board-policy-goal-spec.md change `in which no check went to passed` to `in which no check went from failed to passed`. Add a row to TestStandingOf whose check goes from not tried to passed while the other keeps failing, expected stalled."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/goalround.go#RoundOf
    summary: "A parked goal project reads as due, and filing its evaluation is then refused by the park on every tick and logged as a failure"
    fix: "In `RoundOf`, leave `Due` false while `Parks{bySlug: g.bySlug}.Of(project.Slug)` names a park, and say so in the doc comment."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/boardengine/goalround.go#workWaits
    summary: "An open Sketch marked `can_wait` holds every evaluation back, while the board refuses all but the operator to promote it before the goal is reached"
    fix: "In `workWaits`, do not count an entry whose `GoalNeed` is `GoalNeedCanWait` as work. Only a note carries the mark, so tasks are unaffected. Name the exception in the doc comment."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/goalevaluation.go#tellEvaluation
    summary: "Answers an evaluation replaces with a second call are never told, since the memory holds only the evaluation's slug"
    fix: "Add the time of the latest evaluation's answers to `GoalRound`, set in `RoundOf` from `latest.At`, and keep the slug together with that time in `EvaluationsTold`, so a replaced answer set is told once more. Update the field's comment in internal/dobbyengine/state.go."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/recur.go#recurDue
    summary: "A recurring note marked `can_wait` still files a task each period before the goal is reached"
    fix: "Have `FileRecurring` and `fileRecurringTask` skip a note for which `NewGoals(tasks).WaitsForGoal(note)` holds, by the entries each already reads, and say so in the doc comment of `recurDue` or of the caller that checks it."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/boardengine/goalround.go#FileEvaluation
    summary: "The filing always uses the type label `research`, which a hub may have dropped from `board.yaml`; every filing is then refused and only the dobby's log says so"
    fix: "Use `LabelResearch` when `b.vocab.IsType(LabelResearch)`, and otherwise the project's own labels for which `b.vocab.IsType` holds. Not verified: that every project carries a type label; if one may not, return an error naming the missing label."
  - id: F16
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/goalapproval.go#normalizeGoalFields
    summary: "`goal_need` given in a payload for a task or a project is dropped without a word, though the payload doc says it is accepted on a note alone"
    fix: "Where the upsert payload is judged in internal/boardengine/store.go, refuse a non-empty `goal_need` when the entry the write leaves is no note, naming the field to drop, as `evaluation` is refused on the wrong kind. Keep the clearing in `normalizeGoalFields`, which a promotion needs."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/startgoal.go:285
    summary: "The start-goal help and the overview still say that the work goes on, and the note closes, once the limit is raised, which does not hold for a stall"
    fix: "In the start-goal help, change `Once the operator has raised the limit, run the verb again.` to `Once the work may go on, run the verb again.` In docs/overview.md:1369, change `which lym closes once the limit is raised` to `which lym closes once nothing holds the work back`."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/pawlengine/beamawait.go#noticeDrain
    summary: "The doc comment of `noticeDrain` still defines done work by members and child pairs alone, though an approved goal now holds the line back too"
    fix: "Say in the comment that work towards an approved goal of the beam also keeps the work from counting as done, and that it removes the drain marker as an opened member does."
  - id: F19
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/goal.go#goalCommand
    summary: "The `goal` help says `reached` names each used-up limit, and never names `evaluations_without_progress`; the write section's doc comment likewise omits the new refusal"
    fix: "In the `goal` help, add that `reached` also holds `evaluations_without_progress` when two evaluations in a row showed no progress, keeping the help within its byte cap. In the doc comment of `boardCriticalSectionRollingBack` in internal/boardengine/board.go, add one line that it refuses every session but the operator's a task made of a note that can wait."
---

The diff builds most of what the entry asks for: filing, answering, marking, settling and showing.
What it does not build is the end.
A reached goal changes nothing in how the project runs, although the entry has the work wait for the operator.
The other main gaps are in when an evaluation is due and in who is told when the work stands still.

### [BLOCKING] A reached goal does not stop the work

**Location:** `internal/dobbyengine/goalautonomy.go`, `goalWorkOf`

**Issue:** The entry ends with "The work then waits for the operator's approval."
`goalWorkOf` knows a done project, a withdrawn approval and a reached limit, and answers `going` for a reached goal.
Auto therefore stays on, and triage goes on making tasks of the project's unmarked and needed notes, which the dobby starts.
They change a result that was already evaluated and reported, and no new evaluation follows, since `GoalWorkGoes` is false once the goal is reached.
The only hold is the sentence "start nothing more in the project" in the goal spec, which speaks to the orch, not to the triage agent or the dobby.
The same gap has the hours limit run out while the work waits:
the orch and the operator are then asked to raise a limit for a goal that is reached.
The change description names auto staying on as left out, but no added entry in the record licenses that.

### [MEDIUM] No prompt for the final report when a limit stops the work

**Location:** `contracts/orchrole/role-beams.md`, "A drained beam"

**Issue:** The role text says the drained line comes "once the goal is reached or a limit has stopped the work".
`WorkRemains` first asks `ReadBeamLandBlockers`, which counts every open member task.
A limit holds released tasks without closing them, so the usual stop at a limit leaves members open and the line never posts.
The limit's own notice tells the orch to let the running tasks land and report to the operator, and does not name the final report.
A parked task has the same effect on a reached goal, though there the evaluation's result line points to the policy.

### [MEDIUM] An evaluation can be filed while a task runs

**Location:** `internal/boardengine/goalround.go`, `workWaits`

**Issue:** The entry starts an evaluation "When no task runs or waits in the goal project".
The loop skips a parked entry before it looks at the status, and `scopeChanged` never compares `Parked`, so a running task can be parked.
The evaluation then tries a branch without that task's work.

### [MEDIUM] Work started between filing and start is never evaluated

**Location:** `internal/boardengine/goalround.go`, `newSinceEvaluation` and `startOf`

**Issue:** A run counts as new only when it started at or after the evaluation's start.
A filed evaluation can wait for an account or a slot while another task of the project starts.
That run is then older than the evaluation's start, lands after the evaluation's branch was made, and makes nothing due.

### [MEDIUM] A check not tried can leave the project standing still

**Location:** `internal/boardengine/goalround.go`, `newSinceEvaluation`

**Issue:** `not tried` is for an obstacle outside the result, such as a missing device.
The goal is then not reached, but there may be nothing to build, so no run starts and no evaluation is due.
The goal policy tells the orch to file notes for failed checks and says nothing of a check not tried.
When the operator removes the obstacle, that starts no run either.
The project stands until its hours are used up.

### [MEDIUM] An evaluator's unmarked note passes unseen

**Location:** `internal/boardengine/goalevaluation.go`, `RecordEvaluation`

**Issue:** The entry says "Each note is marked", and that only the needed ones become tasks before the goal is reached.
`findingsOf` skips a note with no mark, and nothing else looks for one.
Such a note is never tested again, and triage may make a task of it at once.
The answer call knows which notes the run filed, so it can hold the rule.

### [MEDIUM] Each machine's dobby may evaluate the same goal

**Location:** `internal/dobbyengine/goalevaluation.go`, `evaluatedHere`

**Issue:** A project the prime drives matches on every machine's prime dobby, since only `GoalBeam` is compared.
Task starts are guarded by `OwnedElsewhere`, and the filing is not.
A recurring task has a slug fixed by its period, so two filings of it meet in one entry.
An evaluation's slug holds the minute, so two filings give two evaluations, both counted against the budget.

### [MEDIUM] The verify-skill rule misses the agents that make the tasks

**Location:** `contracts/specs/board-policy-goal-spec.md`, "How the program is tried"

**Issue:** The entry has the first task that makes the program runnable write the skill.
The rule stands in the goal and tasks topics of the board policy.
The raddle stencil and the triage texts name `lym board entry-types` and neither of those topics,
so the task is likely made without the instruction.

### [MEDIUM] No guard on an evaluation that changes files

**Location:** `internal/runprofile/template.yaml`, `evaluation`

**Issue:** The entry says the run "changes no source file".
The clean gate refuses uncommitted changes only, and `max_bounces: 0` turns Code-Review off, so a committed change lands unreviewed.
The comparable `groundwork` profile halts on a branch that holds a change.
A guard needs a new setting and row check, so the choice is the parent's.

### [LOW] Progress is counted more widely than the entry says

**Location:** `internal/boardengine/goalevaluation.go`, `progressed`

**Issue:** The entry stops the work after two evaluations "where no check went from failed to passed".
The code also counts a check that passes with no earlier tried answer, so a change from not tried to passed puts the stop off.

### [LOW] A parked goal project fails its filing on every tick

**Location:** `internal/boardengine/goalround.go`, `RoundOf`

**Issue:** Every member stands under the project's park, so nothing waits and the evaluation reads as due.
`checkParkedReleases` then refuses the released task, and an intended hold is logged as a failure.

### [LOW] A Sketch that can wait blocks every evaluation

**Location:** `internal/boardengine/goalround.go`, `workWaits`

**Issue:** An open Sketch counts as work whatever its mark.
Marked `can_wait`, it cannot be promoted before the goal is reached, and the goal cannot be evaluated while it is open.

### [LOW] Replaced answers are not told

**Location:** `internal/dobbyengine/goalevaluation.go`, `tellEvaluation`

**Issue:** `answer-goal` lets a run correct its answers, but the orch is told once per evaluation slug and keeps the first result.

### [LOW] A recurring note that can wait still files tasks

**Location:** `internal/boardengine/recur.go`, `recurDue`

**Issue:** The filing adds a task and leaves the note a note, so `checkWaitingNotes` sees no promotion.

### [LOW] The filing depends on a label a hub may lack

**Location:** `internal/boardengine/goalround.go`, `FileEvaluation`

**Issue:** `research` is only in the default `board.yaml`, and the new test had to add it to its own config.
On a hub without it no evaluation comes, and only the dobby's log says why.

### [LOW] A misplaced `goal_need` is dropped silently

**Location:** `internal/boardengine/goalapproval.go`, `normalizeGoalFields`

**Issue:** An upsert that sets the key on a task reports success and stores nothing, while `evaluation` on the wrong kind is refused.

### [LOW] Two texts still speak only of raising a limit

**Location:** `internal/beamcli/startgoal.go:285`

**Issue:** After a stall there is no limit to raise: the operator approves the goal afresh.
The start-goal help and `docs/overview.md:1369` keep the old wording, which the diff corrected elsewhere.

### [LOW] The drain notice's comment is out of date

**Location:** `internal/pawlengine/beamawait.go`, `noticeDrain`

**Issue:** The diff updated `deps.go` and `doc.go` of the package, but not the comment on the function that decides the line.

### [NIT] Two lists lack the new entries

**Location:** `internal/boardcli/goal.go`, `goalCommand`

**Issue:** The help does not name the stall among what `reached` holds.
The doc comment of the board's write section lists its refusals without the new one.

## Rejected

- The knock-off for an unreachable must is left to the orch (code-scope 2): whether a must can be reached is a judgement no code can make from the answers. The code marks a must that failed twice in a row, and the policy tells the orch to file the knock-off and park only that part.
- Entries that are parked or wait on an operator step hold no evaluation back (code-scope 5): holding on them would stop all other work, against "holds only that part". The case of an entry that runs is kept as F3. An unmarked open note holds nothing back by the entry's own words.
- The first evaluation never counts as one without progress (own check): no check can go from failed to passed in it, so measuring from the second fits the entry.
