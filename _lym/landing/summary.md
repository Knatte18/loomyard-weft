# Give a project a goal with checks and a budget that code holds

A project's body can now state a goal under `## Goal` and its checks under `## Checks`, and the project can carry a
`budget` of hours, run starts and evaluations.
An evaluation is a start of a task carrying the new `evaluation` field, set on each task that evaluates the goal.
The operator approves the goal once; from then on lym holds the budget, and the work inside the approval needs
no further go-ahead for `feature` entries.
A project with no goal works as before.

`lym board policy goal` prints the form and the rules, from `contracts/specs/board-policy-goal-spec.md`.

## What changes

- **Goal and checks.** Each check is a must or a should, and is a command with its expected result or a step to do
  in the program with what to see.
- **New verbs.** `lym board goal` shows the goal, its checks and what is used of the budget.
  `lym board approve-goal` records the operator's approval, or takes it back with `--withdraw`.
  `lym board accept-check` records a should accepted as good enough:
  only the operator or an orch may accept, never a must, and only naming an independent agent that agreed.
- **After approval,** only the operator changes the goal, a check or the budget.
  The rest of the body stays editable.
- **Budget.** The board's claim counts each start of a task's run.
  That claim and batten's start guard both refuse a start at a limit.
  Running tasks land, the dobby starts no new one, and the orch and the operator are told which limit was reached.
  `lym beam status` shows the limit a released task waits on.
- **Feature entries.** While the approval stands, the `feature-note` row reads `orch` for entries of that project,
  in triage, in draft-release offers and in the triage agent's releases.

## Decisions to know

- A task's start is counted and held by the budget of each project above it with an approved goal, nested ones included,
  also after that project is done.
  The approval's yes to `feature` entries ends when the project is done.
- A front task is neither counted nor refused, since a running task may need it to land.
- When two machines' boards are merged, their counted starts are joined.
  A change that would leave an approval over a goal or budget other than the approved one is refused,
  and an acceptance of a check that has since changed is dropped.

## To check by hand

- A goal or check the operator changes later reaches the project record the runs read only if the beam's orch adds it
  with `lym loom decision add`:
  `contracts/specs/board-policy-goal-spec.md` asks for that, and no code does it.
- Marking a project done does not lift its reached budget: `Goals.StartRefusal` and `countGoalRun`
  in `internal/boardengine/goalbudget.go`.
- A `## ` or `# ` line inside a fenced code block does not cut the goal section short: `bodySection` in
  `internal/boardengine/goal.go`.
- Retrying the start that used the last run, after its status write failed, is not refused by its own count:
  `Goals.StartRefusal`.
- A goal nested under another does not escape the outer budget: `Goals.approvedAbove` and `countGoalRun`.
- A replay does not merge an approval over a goal the operator never saw: `checkReplayedApproval` and
  `dropStaleAcceptances` in `internal/boardengine/goalapproval.go`.
- The triage agent's prompt allows releasing a `feature` task under an approved goal: `ReleaseWrite` in
  `internal/triageagent/agent.go`.

The test `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose line limit for
`internal/boardcli/cli.go` this change lowers, was not run.
Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** one-way
**Blast radius:** board
