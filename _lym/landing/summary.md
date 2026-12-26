# Give a project a goal, a budget and the operator's approval

A project can now state what it is to reach, how that is checked and what it may cost, and the operator approves it once.
Under that approval the orch may make and release the project's `feature` work without asking for each entry.
A project with no goal works as before.

## The goal

- The project's body states the goal under `## Goal` and the checks under `## Checks`.
  Each check has an id, is a must or a should, and is either a command with an expected result
  or something to do in the program and see.
- The new spec `board-policy-goal-spec.md`, printed by `lym board policy goal`, is the one text of the form and its rules.
- `lym board goal <slug>` prints a project's goal, checks, budget, what is used and what is accepted,
  and refuses a body it cannot read.
  For a task or a note it prints the approved goal the entry stands under.

## The approval

- `lym board approve-goal` records the approval on the project, and `--withdraw` takes it back.
  Every lym session is refused, so only the operator gives it, from a plain shell.
- While it stands, every other session is refused a change to the goal, a check or the budget.
  The rest of the body still takes edits, and the operator's own change keeps the approval.
- `lym board accept-check` lets the orch or the operator accept a should as good enough.
  It records the reason and the independent agent that agreed, and refuses a must.
  A check the operator later changes is accepted no longer.
- The `feature-note` row answers `orch` for each entry under an approved goal, at both levels:
  the triage takes such a note, the draft offers name such a task, and the triage agent may release it.
  An entry outside the project is not affected.

## The budget

- The project's `budget` field holds `hours`, `runs` and `evaluations`.
  A task carrying `evaluation` counts as an evaluation, and as a run.
- The board counts a start in the same write that claims the task, so starts at once cannot pass a limit together.
- At a limit no further task of the project starts, by the dobby or by hand, while the runs in flight go on and land.
  The orch gets one notice naming the limit, and the operator a user note that closes once the limit is raised.

## Design decisions

- Starts are stored as a list, not a number, so the merge of two machines' boards keeps the starts of both.
  `entrymerge.Field` gained an optional `Join` for this.
- An entry belongs to the nearest approved goal above it, so the tasks of a project inside the project count too.
- A front task is neither counted nor held, since a running task may need it to land.
- An approval after a withdrawal counts from zero, and changing a limit does not.
- The refusals rest on the session's strand name, as the park's do: they stop a mistaken write, not a determined one.

## To check by hand

- No test suite was run while this was written; the packages were only compiled and vetted.
- The approval, the hold at a limit and the user note have not been tried on a live hub.
- Every machine of a hub needs this build before a goal is approved there:
  an older one neither counts starts nor holds the limits.

## New tests

- `internal/boardengine/goal_test.go` is new, since no test covered a project's goal:
  - `TestParseGoal`: the form of the goal and its checks.
  - `TestGoalGuards`: who may approve, change and accept.
  - `TestClaimRunStart_CountsOnTheBudgetOfTheApprovedGoal`: the counting, and the refusal at a limit.
- `TestStartReady_ReachedBudget` in `internal/dobbyengine/starts_test.go`:
  telling the orch and the operator of a reached budget, once per limit.

## Merge danger

**Door:** one-way
**Blast radius:** board
