# Hold a goal project's interview and take the operator's approval there

A goal project starts with a `motif` run, after which the rest of the project runs without the operator.
This change makes the interactive Discussion of that run draw out what the operator wants,
and lets them approve the goal in the same pane.
It is turned on per run with `motif.discussion.goal_interview`, beside `motif.discussion.interactive`;
every other `motif` run passes over what follows.

## What changes

- **The interview** reads the project and every dossier it names before its first question, in place of a study of its own.
  It asks what the operator pictures, the examples they like and what would disappoint them.
  Its record also holds `## Checks` and `## Budget`, and the discussion check reports a malformed goal, check or budget
  as `goal-form`.
- **The review** escalates nothing to the run's parent.
  It files what it leaves open under `## Open risks`, for the operator.
- **A new `Goal-Approval` row** ends `motif-recipe.yaml`.
  Its interactive session settles the open points with the operator, then presents the goal, checks and budget.
  The record is stored on the run's board entry only after the approval.
  The tapestry recipe runs these rows through its `Motif` block, so every tapestry run holds the row too,
  passes over it unless `goal_interview` is set, and numbers each later stage one higher.
- **Two role verbs.** `lym loom goal-propose` checks the record and notes the version put to the operator.
  `lym loom goal-approve` writes the goal, checks, budget and approval to the project.
- The run is refused without `motif.discussion.interactive`, for a task in no project,
  and for a project whose goal is already approved.

## Design decisions

- **What counts as approval.** `goal-approve` takes only `approve goal` as a whole message,
  typed by the operator in that session after the last `goal-propose`, over an unchanged record.
  The new `shuttleengine.ReadNewestTurn` reads who started the turn, so mail or the session's own word does not count.
- **A second way to approve a goal.** `Board.ApproveInterviewedGoal` is open to every session,
  unlike `lym board approve-goal`.
  It does not check the operator's consent itself: its caller, `goal-approve`, does.
- **`operator_settles_setting` on a `Bouncer` row** accepts an escalated round at once and carries its open findings on.
  A recipe that sets it without `carry_over` is refused.
  A round with a `decision` finding or a handed-over `design` finding is first re-judged or run on while it can be.
- `lym loom decision add` and `decision replace` are refused while `Goal-Approval` runs, as during `Discussion-Write`.

## To check

- Whether the automatic accept skips a check it needs.
  `holdBeforeOperator` re-judges or runs on a round only on the `decision` route;
  an escalation for another cause passes through `acceptForOperator` at once, both in `internal/shedadapters`.
- That a handed-over `design` finding of low severity reaches `## Open risks`:
  `addDecisionAcceptFindings` in `internal/shedadapters/bouncercarryover.go` now takes handed findings at any severity.
- That `lym loom decision store` at `Goal-Approval` sends the reader round in no loop:
  `storeBeforeApprovalRefusal` in `internal/loomcli/goalapproval.go` now names only the way through that session.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` is edited here and was not run:
  `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.
- Run one goal interview end to end in a live pane, through typing `approve goal`.

## Merge danger

**Door:** two-way
**Blast radius:** loom
