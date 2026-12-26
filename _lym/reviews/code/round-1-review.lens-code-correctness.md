```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens, read-only.

## List: each function or branch, the case run, the result

**`goal.go`**
- `ParseGoal`: an empty body, empty goal text, no must, and no checks are each refused. Correct.
- `bodySection`: CRLF, a heading found twice and a missing heading are correct. A fenced block holding `# comment` under `## Goal` is **wrong** (F1).
- `parseChecks`:
  - Correct: a duplicate id, a field given twice, `- run:` with no value, a continuation before any field, mixed run/see.
  - A continuation line that starts with `-` is refused, not misread.
- `Goal.Check` and `Check.field`: an unknown id and all four names are correct.

**`goalapproval.go`**
- `normalizeGoalFields`: a nil budget, a zero limit, a budget on a task, and `evaluation` on a note are correct.
- `ApproveGoal`: already approved, done, unparseable and nil budget are each refused. A new approval after a withdrawal resets the counts. Correct.
- `WithdrawGoal`: a goal that is not approved is refused. Correct.
- `writeGoal`: a named strand is refused. Correct.
- `AcceptCheck`: an empty reason, an empty agreer, an orch as agreer, a must, an unknown id and a repeat are correct.
- `changeProject`: a missing entry and an entry that is no project are refused, and nothing is saved. Correct.
- `keepGoalFacts`: a rename, a kind change, a changed check and an unparseable body are correct in the locked write. The replay does not run it (F3).
- `checkGoalChanges`:
  - Removal, a nil budget, an operator edit and a done project are correct.
  - Its comparison inherits F1, and the replay does not run it (F3).

**`goalbudget.go`**
- `GoalUseAt`: a start before the approval, a clock behind the approval, and exactly N hours are correct.
- `ReachedLimits`: a nil budget, one below the limit and at the limit are correct.
- `Goals.Of` and `Approved`: a missing slug, a project cycle and nested projects are correct.
- `StartRefusal`: a front task and a note are correct. A task that already holds a run status is **wrong for the start guard** (F2).
- `countGoalRun`: a front task, a run status, a reached limit and no goal are correct.
- `joinGoalRuns`: an empty side, a shared start and a reset on one side are correct.
- `RaiseBudgetWayForward`: the rendered JSON has balanced braces. Correct.

**Board write path and batten**
- `ClaimRunStart` and `writeRunStatus`: a draft, done, absent, same-status and refused entry are correct. A refusal writes nothing.
- `claimFreshStart`: a budget refusal, another error, and unclaimed are correct.
- Retry after `seedFreshStatus` claimed the entry and its status write failed: **wrong** (F2).
- `startGuard.Budget`: an absent entry, a failed board read and a nil seam are correct. An entry already claimed is F2.
- `SetBoardStatus` at Worktree-Create: an entry already claimed is not counted again. Correct.
- `claimBoardEntry`: it follows the counted seeding claim, so a fresh start counts once. Correct.

**Merge and replay**
- `entrymerge.Change` with `Join`: origin unchanged, both sides changed, and equal values are correct.
- Replay of `goal_approved` and `goal_accepted` onto a changed body: **wrong** (F3).

**Dobby**
- `tellReachedBudgets` and `tellReachedBudget`:
  - Correct: a failed state read, a failed notice, a failed note filing (the retry uses the same slug), a failed close, a nil `FileNote`, and a raised limit.
- `heldByEntry`: a reached budget holds the start. Correct.
- `startReady` near the limit: the count stays within the budget, but the extra tasks are reported as refused starts (F4).

**Autonomy table, triage and verbs**
- `Decide` with `GoalApproved`: an unread level gives the off cell; both levels that read give orch. Correct.
- `covered`, `judgeTriageRelease` and `PlanReleases`: a feature entry with and without an approved goal is correct.
- `printGoal`: a missing entry, a task under no goal, a goal not approved yet, and a nil budget are correct.

## Findings

**F1 — MEDIUM, design — `internal/boardengine/goal.go#bodySection`**
- **Summary:** A line starting `# ` or `## ` inside a fenced code block ends the section, so the goal text after it is not part of the approved goal.
- **Case:** `## Goal` holds a fenced shell block with `# build it`, then the line "It never uses the network."
  - `Goal.Text` stops before the comment, and approval succeeds.
  - An agent may then delete the last line. `checkGoalChanges` compares two equal truncated goals and lets it pass.
  - Under `## Checks`, such a line silently drops every check after it.
- **Evidence:** the `strings.HasPrefix(line, "# ")` case in `bodySection`; the `reflect.DeepEqual(approved, goal)` comparison in `internal/boardengine/goalapproval.go#checkGoalChanges`.
- **Fix:** track fence state in `bodySection` and match headings only outside a fence. Add a row to `TestParseGoal`.

**F2 — MEDIUM, design — `internal/boardengine/goalbudget.go#StartRefusal`**
- **Summary:** The start guard refuses the retry of a start that is already claimed and counted, once that start used the last run.
- **Case:** `runs` is 30, with 29 used.
  - The claim records start 30 and sets the run status, then the status file write fails.
  - The error says to run `lym batten run <slug>` again, "which takes the same claim".
  - On that retry no status file is found, so the guard calls `StartRefusal`, which sees 30 of 30 and refuses.
  - The dobby does not start it either, since the entry's status is no longer empty. That leaves a cancel or a raised budget.
- **Evidence:** `internal/battencli/seedstatus.go:32`; the `!found && g.Budget != nil` block in `internal/battencli/startguard.go#refuse`. `countGoalRun` exempts `IsRunStatus(task.Status)`, and `StartRefusal` does not.
- **Fix:** return nil from `StartRefusal` for a task whose status is a run status. `countGoalRun` already skips such an entry.

**F3 — MEDIUM, design — `internal/boardengine/replay.go#changeEntry`**
- **Summary:** The replay merges `goal_approved`, `goal_accepted`, `body` and `budget` as independent fields, so an approval can land on a goal the operator never saw.
- **Case 1:** The operator approves on machine A while an agent on machine B edits the still unapproved checks and pushes first. A's commit replays with only `goal_approved` changed, so the approval stands over B's checks. The reverse order also passes: B's body edit is applied over an approval already on origin.
- **Case 2:** An acceptance of S2 replayed over an operator's change to S2 stays, although `keepGoalFacts` drops it in a normal write.
- **Evidence:** `replayFields` in `replay.go` (the budget, approval and accepted rows). `Apply` and the part of `changeEntry` I read call neither goal check; my read ended at its `len(applied) == 0` branch, and that the rest calls neither rests on the inherited reading.
- **Fix:** in `changeEntry`, refuse a change that brings an approval when origin's goal or budget differs from the commit's. Refuse a goal or budget change over an approval the commit's parent did not hold. Drop acceptances whose check differs.

**F4 — LOW, design — `internal/dobbyengine/starts.go#startReady`**
- **Summary:** One tick can start more tasks than the budget has runs left, and each extra one becomes a refused start with its own notice and backoff.
- **Case:** 29 of 30 runs are used, with three ready tasks and three free slots. All three first passes spawn; one claims the last run. The other two exit refused, and the orch gets two "dobby could not start the task" lines beside the budget notice.
- **Evidence:** the tasks are read once before the loop in `startReady`, and `firstPassExited` sends the exit to `refusedStart`. The budget itself is not exceeded.
- **Fix:** count this tick's starts per goal project against the runs left, or treat a budget refusal as a hold with no notice.

Outside my lens: the comment in `internal/boardengine/replay_test.go` now reads "withParkedgives", with a space lost.

I ran no build or test; every result above comes from reading the code. I created no throwaway repository.

## Tool calls
1. `goal.go`, `goalapproval.go`, `goalbudget.go`: my context held only a summary of these bodies.
2. `reachedbudget.go`, spans of `board.go`, `boardcli/goal.go`: same reason.
3. `seedstatus.go`, `wire.go` 925-1000, and the diffs of the guard, replay, merge, table and triage code: same reason; `wire.go` calls `claimBoardEntry`.
4. The saved output of call 3, which was too large to display.
5. The replay field table, the head of `MergeTasks`, `isOperatorOrOrchSession`, `entryTime` and the `WaitReminders` wiring: helpers the changed code calls.
6. `commitstatus.go` 120-215, the replay's `Apply` and part of `changeEntry`, the guard's order and the rest of `MergeTasks`: needed to run the claim, retry and replay cases.
