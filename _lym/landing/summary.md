# Evaluate an approved goal when its work runs dry, until it is reached

An approved goal had checks and a budget, but nothing tried the result against the checks or decided when the work was done.
The dobby now has the board file an evaluation when the goal is due one, and the board settles from its answers where the goal stands.

## What changes

- **When an evaluation is filed.**
  No task, Sketch or needed note may still wait under the project, and something must be new since the last evaluation:
  a task has run, a check is new or reworded, or an operator step the goal needed is done.
  A task whose run has not ended always holds it back, a halted or parked one too.
  A parked project gets no evaluation, and `lym board policy goal` states the other exceptions.
- **What it does.**
  It is an ordinary darn task on a new `evaluation` profile, instructed by `lym board policy evaluation`.
  It tries each check in the built program, changes no file and files notes.
  Only the first evaluation makes a broad search; later ones test the checks and the first one's findings.
- **Answers.**
  The new `lym board answer-goal` takes one answer per check, `passed`, `failed` or `not tried`, each with evidence.
  It refuses while a note the run filed has no `goal_need`.
  `lym board goal` also prints whether the goal is reached, each check's standing and the notes that can wait.
- **Notes.**
  `goal_need` marks a note `needed` or `can_wait`.
  A `can_wait` note is left out of triage, files no recurring task,
  and only the operator can make a task of it before the goal is reached.
- **End of the work.**
  A reached goal turns the beam's auto off, and `lym beam start-goal` refuses it.
  Two evaluations in a row after the first, with no check going from failed to passed, stop the work as a used-up limit does;
  only a new approval lifts that stop.
  The orch is asked for a final report, and `[beam drained]` waits until the goal is reached or the work is stopped.
- **The program's `verify` skill.**
  The goal project keeps `.claude/skills/verify/SKILL.md`, which says how to build, start, steer and stop the program.
  The policies the agents read say which tasks write or update it.

Upsert payload handling and the dobby's plan-ahead reader move to their own files, to keep file lengths within their limits.

## Decisions to know

- Nothing but the instruction stops an evaluation from changing the repository, and this gap is accepted for now.
  Its profile runs no Code-Review round, so a commit it made would land unreviewed.
  Halting a run that changes a file is left for later work.
- A halted evaluation or task holds back further evaluations until its run ends,
  also where the orch has parked the work of a check the project cannot reach.
- A run that starts after an evaluation is filed counts as new, even if it lands before the evaluation's branch is made.
  That can cost one extra evaluation.

## To check by hand

- `internal/dobbyengine/goalautonomy.go`, `goalWorkOf`: a reached goal must end the work,
  so that auto goes off and no limit notice follows (tested in `TestStartReady_ReachedBudget`).
- `internal/boardengine/goalround.go`, `workWaits`: no evaluation is filed while a task runs, also a parked one
  (tested in `TestEvaluationRounds`).
- `internal/boardengine/goalround.go`, `newSinceEvaluation`:
  a run started between an evaluation's filing and its start must make the next one due
  (tested in `TestEvaluationRounds`).
- `internal/boardengine/goalround.go`, `newSinceEvaluation`, and `contracts/specs/board-policy-evaluation-spec.md`:
  a `not tried` check that needs the operator must not leave the project standing still once their step is done
  (the done step is tested in `TestEvaluationRounds`; whether the evaluator files the step rests on the policy).
- `internal/boardengine/goalevaluation.go`, `RecordEvaluation`: an evaluator's note with no `goal_need` must be refused
  (tested in `TestEvaluationRounds`).
- `internal/dobbyengine/goalevaluation.go`, `evaluatedHere`: on a hub with several machines,
  only the project owner's dobby may file the evaluation
  (tested in `TestStartReady_ReachedBudget` with a project marked as owned elsewhere, not across machines).
- `internal/dobbyengine/reachedbudget.go` and `contracts/orchrole/role-beams.md`:
  at a limit the orch must be asked for the final report, although `[beam drained]` may never come.
- `contracts/stencils/raddle/raddle-template-agent.md` and `contracts/specs/beam-triage-spec.md`:
  the agents that make tasks must be led to the rule on the `verify` skill.
- No test covers these:
  a parked project getting no evaluation, a `can_wait` Sketch not holding one back, the recurring-note skip,
  the fallback type label when the board has no `research`, the refusal of `goal_need` on a non-note,
  and `start-goal` refusing a reached goal.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was not run, and its ratchet entry changed.
  Run `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** one-way
**Blast radius:** board
