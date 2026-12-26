---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: "internal/boardengine/replay.go#changeEntry"
    summary: "The replay merges goal_approved, goal_accepted, body and budget as independent fields, so an approval can stand over checks or a budget the operator never saw, and an acceptance can stand over a changed check."
    fix: "In changeEntry, after replayFields.Change and before the entry is stored, judge an incoming project whose GoalApproved is set. The approving side is commit when commit.GoalApproved differs from before.GoalApproved, and origin when origin.GoalApproved differs from before.GoalApproved. When neither differs, the local write was judged against the approval already and passes. When the goal ParseGoal reads from the body, or the Budget, differs between incoming and the approving side, return the label with an error, so the change is reported refused; its way forward is that the operator reads the goal and approves it again. Put the comparison in goalapproval.go beside checkGoalChanges. Also drop from incoming.GoalAccepted each acceptance whose check differs between the goals of commit.Body and origin.Body. Add rows to the replay table in internal/boardengine/replay_test.go for an approval replayed onto a body with a changed check, a body change replayed onto an approval its parent did not hold, and an acceptance replayed onto a changed check."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: "internal/boardengine/goal.go#bodySection"
    summary: "A line starting `# ` or `## ` inside a fenced code block ends the section, so the goal text after it is silently left out of the parsed goal and any session may change it after the approval."
    fix: "In bodySection, track the open fence with openFenceAfter from internal/boardengine/renderbody.go (same package), as forEachBodyHeading there does, and treat a line as a heading only while no fence is open and the line opens none. A line inside a fence belongs to the section it stands in. Add a row to TestParseGoal whose `## Goal` holds a fenced block with a `# comment` line and text after the block, and expect the whole text in Goal.Text."
  - id: F3
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: "internal/boardengine/goalbudget.go#StartRefusal"
    summary: "A start that claimed the last run and then failed to write its status cannot be retried: the start guard refuses it for the limit the start itself used up, though the error tells the caller to run it again."
    fix: "In StartRefusal, return nil also when IsRunStatus(task.Status) is true, and say in its docstring that a task whose run has started is not refused. countGoalRun already skips such an entry, and DobbyTasks asks only for released tasks, so neither changes. In TestClaimRunStart_CountsOnTheBudgetOfTheApprovedGoal, assert that NewGoals over the board's entries gives no StartRefusal for a task claimed as the last run."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: "internal/boardengine/goalbudget.go#StartRefusal"
    summary: "Marking a project done lifts its reached budget: its released member tasks are then neither held nor counted, so the dobby starts them past the limit, and any session that may set a status can cause it."
    fix: "Let the budget hold and count for a project whose GoalApproved is set, done or not, while Goals.Of and Approved keep asking GoalStands for the feature-note row. In goalbudget.go, add an unexported lookup of the projects above an entry with GoalApproved set, use it in StartRefusal and countGoalRun, and move the limit arithmetic of ReachedLimits into an unexported function without the GoalStands check, which ReachedLimits keeps. Say in the budget section of contracts/specs/board-policy-goal-spec.md that a done project's budget still holds the tasks left in it. Add a row to TestClaimRunStart_CountsOnTheBudgetOfTheApprovedGoal that claims a member of a done project at its limit."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: "internal/boardengine/goalbudget.go#countGoalRun"
    summary: "With an approved goal nested under another, a start is counted on and held by the nearest project only, so work goes on in the outer project after its own limit is reached, against the spec's text that `runs` counts each start in the project."
    fix: "In StartRefusal, walk every project above the task whose approved goal holds (see F4 for done ones), nearest first, and return the refusal of the first that has reached a limit. In countGoalRun, append the GoalRun to each of those projects, not to the nearest alone. Update both docstrings and the ones in internal/boardengine/doc.go that name one project. Add a row to TestClaimRunStart_CountsOnTheBudgetOfTheApprovedGoal in which the project levels has an approved goal of its own under game and game is at its limit."
  - id: F6
    severity: MEDIUM
    class: design
    origin: "lens:code-affected-set"
    location: "internal/triageagent/agent.go#ReleaseWrite"
    summary: "The triage agent's prompt still forbids releasing any task labelled `feature`, so the release under an approved goal that the board guard now admits is never made."
    fix: "Change the exception in ReleaseWrite to a task that carries the `feature` label and stands under no approved goal, or whose body records an operator hold. Tell the agent that `lym board goal <slug>` of the task prints the approved goal it stands under and is an error when there is none. Unverified: that the triage strand's guards let it run `lym board goal`; when they do not, leave the verb out and say that the board refuses the release of a feature task under no approved goal and that the agent then leaves it a draft. internal/triageagent/agent_test.go compares with the constant, so it needs no change."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: "contracts/specs/board-policy-goal-spec.md:62"
    summary: "Once a beam has its project record, a check the operator changes on the board never reaches the record its runs read, and no text says that the change must be recorded there too."
    fix: "In the section `## The approval`, after the bullet that says only the operator changes the goal, a check or the budget, add a bullet: once the project's beam has its project record, the beam's orch also records the operator's change of the goal or a check there with `lym loom decision add <beam-slug>`, since the runs in the beam read the record and not the board."
  - id: F8
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: "internal/dobbyengine/starts.go#firstPassExited"
    summary: "One tick can start more tasks than the budget has runs left, and each one the claim then refuses becomes a refused start with its own orch notice and a backoff that outlasts a raised limit."
    fix: "In the default case of firstPassExited, before refusedStart, read d.deps.Tasks() and look the slug up. When its BudgetReached is not empty, clear the slug's start record with updateStart and post no notice: heldByEntry holds the task from the next tick, and the budget notice has its own line. When the read fails, go on to refusedStart as now. Say so in the function's docstring, and add the case to TestStartReady_ReachedBudget."
  - id: F9
    severity: LOW
    class: scope
    origin: "lens:code-scope"
    location: "contracts/specs/board-policy-goal-spec.md:53"
    summary: "The spec says that no new task starts at a limit, whoever starts it, and that `runs` counts each start, but the code neither holds nor counts a front task."
    fix: "In the section `## The budget`, after the sentence that ends in `whoever starts it`, add that a front task is the exception: it still starts and is not counted, since a running task may need it to land."
  - id: F10
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/dobbyengine/doc.go:944"
    summary: "The package doc still says that the triage agent releases its tasks bar a feature task, with no exception for an approved goal."
    fix: "Change `bar a feature task` to `bar a feature task under no approved goal`, as docs/overview.md words it."
  - id: F11
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "docs/overview.md:1324"
    summary: "The dobby section says that triage covers `feature` notes under an approved goal, and two lines later that it leaves out a `feature` note without condition."
    fix: "Change the item to: a `feature` note while the `feature-note` row keeps it for the operator, so it matches the condition in the passage at line 2989."
  - id: F12
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/beamcli/doc.go:206"
    summary: "The list of what a released task can wait on in the `status` doc leaves out the reached budget that the section now prints."
    fix: "Add a reached budget of the task's approved goal to the sentence that lists another machine's ownership, a pause, a start batten refuses and a refused start."
  - id: F13
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/boardengine/replay_test.go:155"
    summary: "The diff broke the comment of an unrelated helper, which now opens with the word withParkedgives."
    fix: "Restore the line to: // withParked gives the entry reason as the reason it is parked."
---

The change builds every goal point of the record.
Approval, counting, the hold and the opened `feature-note` row work for the ordinary case: one project on one machine.
The defects are at the edges of that case, and none blocks.
I read the code and ran no build, gate or test.

### [MEDIUM] A replay can leave an approval over a goal the operator never saw

**Location:** `internal/boardengine/replay.go#changeEntry`

**Issue:** `replayFields` merges `body`, `budget`, `goal_approved` and `goal_accepted` one by one, and `changeEntry` calls neither `checkGoalChanges` nor `keepGoalFacts`.
Say the operator approves on one machine, while an agent on another machine edits the still unapproved checks and pushes first.
The approval commit changes only `goal_approved`, so it lands over the agent's checks.
In the other order, the agent's body edit lands over the approval on origin.
An acceptance likewise survives an operator's change of its check made on the other machine, although `keepGoalFacts` drops it in a normal write.
The record gives the approval to the operator alone, for the goal as they read it.

### [MEDIUM] A comment line in a code block cuts the goal short

**Location:** `internal/boardengine/goal.go#bodySection`

**Issue:** `bodySection` ends a section at any line with the prefix `# ` or `## `, also inside a fence.
Take a goal with a shell block that holds `# build it`, followed by "It never uses the network."
`Goal.Text` stops before the comment, and the approval succeeds.
An agent can then delete the last sentence: `checkGoalChanges` compares two goals cut at the same line and finds them equal.
`lym board goal` does not show the lost text either.
The package already has the fence rule, in `openFenceAfter`.

### [MEDIUM] The last run cannot be retried after a failed status write

**Location:** `internal/boardengine/goalbudget.go#StartRefusal`

**Issue:** `seedFreshStatus` claims the entry, which counts the start, and then writes the status file.
When that write fails, its error says to run `lym batten run <slug>` again, "which takes the same claim".
If that start was number 30 of 30, the retry finds no status file, so the start guard asks `StartRefusal`, which reads 30 of 30 and refuses.
`countGoalRun` exempts an entry with a run status, and `StartRefusal` does not.
The dobby does not start the task either, since its status is not empty.

### [MEDIUM] Marking the project done lets its remaining tasks start past the limit

**Location:** `internal/boardengine/goalbudget.go#StartRefusal`

**Issue:** `Goals.Of` accepts only a project for which `GoalStands` is true, and that is false for a done project.
Neither `checkProjectRules` nor `checkGoalChanges` refuses the done status while the project has open members.
So when a limit has stopped the work and the orch marks the project done with released tasks left in it, `BudgetReached` empties for those tasks.
The next tick starts them, uncounted.
This can happen by accident at exactly the point where the work is being closed.

### [MEDIUM] An outer project's budget does not cover a nested approved goal

**Location:** `internal/boardengine/goalbudget.go#countGoalRun`

**Issue:** both `StartRefusal` and `countGoalRun` use `Goals.Of`, which returns the nearest standing goal.
A task in an inner project with an approved goal of its own is so neither counted on the outer project nor held once the outer one has reached a limit.
The spec says that `runs` "counts each start of a task's run in the project" and that at a limit "no new one starts".
Only the operator can approve the inner goal, so this needs two approvals, but nothing tells them that the second takes work out from under the first budget.

### [MEDIUM] The triage agent is still told never to release a feature task

**Location:** `internal/triageagent/agent.go#ReleaseWrite`

**Issue:** the prompt text reads "unless it carries the `feature` label or its body records an operator hold".
The diff opens that release in `judgeTriageRelease`, and `docs/overview.md` says the agent makes it for a task under an approved goal.
The agent follows its prompt, so the task stays a draft until the draft offer reaches the orch.
The work is delayed, not lost.

### [MEDIUM] A changed check does not reach the runs that read the project record

**Location:** `contracts/specs/board-policy-goal-spec.md:62`

**Issue:** the record wants each run in the beam to read the goal and the checks in the project record.
That record is written once from the project's body: by the comment on `ProjectRecordHeld`, a later body edit "never reaches the record, since Record-Write keeps the record it finds".
The spec, and the refusal in `ApproveGoal`, send the operator to `lym board upsert` alone.
The members' directive reads the record and its added entries, so without `lym loom decision add` the runs keep working to the old check.

### [LOW] Starts beyond the last run are told as refused starts

**Location:** `internal/dobbyengine/starts.go#firstPassExited`

**Issue:** `startReady` reads the board once per tick.
With 29 of 30 runs used, three ready tasks and three free slots, it spawns all three.
One claims the last run, and the claim or the guard refuses the other two.
The budget holds, but the orch gets two lines saying the dobby could not start the task.
Each task also gets a backoff keyed to its own fingerprint, which a raised limit on the project does not reset.

### [LOW] The spec does not name the front-task exemption

**Location:** `contracts/specs/board-policy-goal-spec.md:53`

**Issue:** `StartRefusal` and `countGoalRun` both pass a front task by, for the good reason that a running task may need it to land.
The spec calls itself the one statement of the budget and says "no new one starts, whoever starts it".
Only `docs/overview.md` mentions the exemption.

### [LOW] The dobby package doc keeps the old release rule

**Location:** `internal/dobbyengine/doc.go:944`

**Issue:** the line reads "releases it, bar a feature task".
The diff updated the coverage lines of the same file and `docs/overview.md`, but not this line.

### [LOW] The overview contradicts itself on feature notes

**Location:** `docs/overview.md:1324`

**Issue:** line 1322 now says that triage covers the `feature` notes under an approved goal.
Line 1324 still says that it leaves out "a `feature` note, which the `feature-note` row keeps for the operator", as if the row always did.

### [LOW] The status doc leaves out the new wait

**Location:** `internal/beamcli/doc.go:206`

**Issue:** `lym beam status` now prints "a reached budget: " for a held task, from `internal/battencli/overviewdobby.go`.
The doc's list of what a released task can wait on does not hold it.

### [NIT] A comment lost a space

**Location:** `internal/boardengine/replay_test.go:155`

**Issue:** "withParked gives" became "withParkedgives" in an edit the task did not need.
Two lenses reported it.

## Rejected

- An orch can move a task out of the project and start it outside the budget: the task then also loses the approval's yes, and the record bounds the work in the project, not the orch's other work.
- The claim `SetOwners` makes at Worktree-Create sets a run status without counting it: on a fresh start it follows the counted claim of `seedFreshStatus`, so the start is counted once.
- `startReady` now reads the board at `beam.max_runs: 0`: telling a reached limit there needs the read, and the step still starts nothing.
- `accept-check` cannot verify that the agent named in `agreed_by` agreed: the record asks that the acceptance be recorded, and the verb refuses an empty name, the caller's own and an orch's.
