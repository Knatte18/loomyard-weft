---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "An evaluation now records the operator's steps the goal needed when it answered (`GoalEvaluation.Steps`), and any of them done makes one due. The proposed `FiledBy == latest.Slug` test misses a step an earlier evaluation filed and that is still open."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "A recurring note that can wait is skipped only while the goal above it is unreached. Skipping on `WaitsForGoal` alone, as proposed, would file nothing after the goal is reached either, until the project is done."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `GoalRound.Reached`; a reached goal ends the beam's goal work, its used-up limit is told to no one, and `start-goal` refuses it.
  `selfDrivenGoalRuns` in `internal/loomcli/pawlwiring.go` now asks `GoalWorkGoes`, so Beam-Up turns no auto on for a reached goal.
- F2: the limit's notice asks for the final report, and the role text and overview say when the drain line does not come.
- F3: a task with a run status always holds an evaluation back.
  The test showed that an open operator step already holds nothing back, since it waits on itself, so no line was added for that.
- F4: newness is measured from `GoalEvaluation.Filed`.
- F5: see the disposition; the evaluation spec asks for the `user` note and the goal spec says what the orch does.
- F6: `answer-goal` refuses while the run has an open unmarked note, `user` notes included.
- F7: `DobbyTasks` sets `OwnedElsewhere` on a project whose goal stands, and `evaluatedHere` leaves such a project out.
  `heldByEntry` in `internal/dobbyengine/starts.go` judges `OwnedElsewhere` per task, so no other hold covered the filing.
- F8: one pointer in the raddle stencil and one in the triage spec, worded apart for the repeated-line guard.
- F10 to F19: as the review's `fix` keys say, but for F14.
  For F15, `validateLabels` requires a type label on every project at write time; the error covers one whose labels `board.yaml` later dropped.
- File-length guard: the upsert payload keys moved to `internal/boardengine/upsertpayload.go`,
  the plan-ahead reader to `internal/battencli/dobbyplanahead.go`, and the ratchet entry of `store.go` is lowered.
- The change description is updated; `lym loom validate-description` passes.

Commits: the findings' edits were made and gated together, then committed by path in groups.
Commit `58ced8912` does not build on its own, since it lacks `upsertpayload.go`; `319c5d5db` adds it.

Tests red-checked, each with its code broken and then restored:

- `TestStandingOf/ACheckFirstTriedIsNoProgress` (F10): read not stalled.
- `TestEvaluationRounds`: an evaluation was filed beside a parked running task (F3);
  an unmarked note was accepted (F6);
  nothing was filed after a run that started between filing and start (F4);
  nothing was filed once a needed step was done (F5).
- `TestStartReady_ReachedBudget`: auto stayed on at a reached goal (F1); a notice went out for a reached goal at a limit (F1);
  the project owned elsewhere was evaluated and told (F7); replaced answers were not told (F13).

No test covers F11, F12, F14, F15, F16 or the `start-goal` refusal of F1.

## Self-check

- fix-code-consistency, MEDIUM, stale package doc of `boardengine`: fixed.
- fix-code-consistency, MEDIUM, three texts silent on a reached goal turning auto off: fixed.
- fix-code-consistency, LOW, `beamcli` doc misses the reached-goal refusal: fixed.
- fix-code-correctness, MEDIUM, a step filed by an earlier evaluation makes nothing due: fixed differently (`GoalEvaluation.Steps`).
- fix-code-correctness, LOW, a done project's orch was asked for a final report: fixed.
- fix-proposal, MEDIUM, a halted run holds evaluations back: fixed differently, by saying so in the goal spec and the doc comment; see Deferred.
- fix-proposal, LOW, a run that starts after the filing may land before the evaluation's branch: disputed.
- fix-proposal, LOW, a second limit asked for the report again: fixed.

## Disputed

- fix-proposal, run between filing and branch (not a review finding). Ground: every fix worse.
  `GoalRun` (`internal/boardengine/goalbudget.go`) records a run's start and nothing of its landing,
  so a later bound than the filing would leave unevaluated a run that lands after the branch was made, which is F4's defect.
  The cost of the case is one extra evaluation.

## Deferred

- A choice for the parent, from the self-check: a halted run (`blocked`, `paused`) keeps a run status, so it holds every evaluation back.
  Where the orch parks the work of a stuck must and one of those runs has halted, no evaluation comes until that run ends.
  Narrowing the hold to a running state would read the state half of the status, which `internal/boardengine/runlock.go` calls display only.

## Handed to the parent

Nothing.

## Rulings

None.
