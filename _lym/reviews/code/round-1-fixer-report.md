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
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: with `OperatorSettles` set, `routeDecisions` now calls the new `holdBeforeOperator` before a first escalation.
  It re-judges a refused accept while budget is left,
  and runs another round over an open BLOCKING entry of a class other than `decision` outside the soft-cap window.
  A recorded accept is settled with `acceptRound`.
  The `OperatorSettles` comment, `doc.go` and the recipe spec say so.
  The unverified fact holds: in a round that routes findings to the parent, the next review must resolve a held finding by quoting an added entry's title or keep it open and carry it (`burlerengine/roundcheck.go`).
  That gate lets a review through once its re-prompts are spent.
- F2: `addDecisionAcceptFindings` also carries every handed finding when `OperatorSettles` is set.
- F3: `storeBeforeApprovalRefusal` names both approval rows, and only Goal-Approval for a run standing there.
- F4: `recordGoalApproved` compares the record's goal, checks and budget with the project's through the new `Task.HoldsGoal`,
  which `ApproveInterviewedGoal` now uses too.
  The test's project and record fixtures did not state a goal or budget, so both do now.
- F5: `ReadNewestTurn` returns the error when the events file cannot be opened.
- F6: the Bouncer entry refuses `operator_settles_setting` on a row with no `carry_over`.
- F7: the recipe spec and the overview say that no escalation awaits the parent.
- F8: the `ApproveDiscussion` comment in `wiring.go` says a goal interview's record is not stored there.
- F9: the overview no longer calls the `Motif` block's rows the Discussion rows.

Red checks, each by breaking the covered code, running the test and restoring:

- `TestBouncer_AutoAccept`, both new hold rows (F1): failed with `Call() outcome = "done"; want "stuck"`.
- `TestBouncer_AutoAccept`, the handed-over LOW finding row (F2): failed with `carried finding keys = ""; want "P1"`.
- `TestRecordGoalApproved/TheProjectHoldsAnotherBudget` (F4): failed with `recordGoalApproved() = true`.
- `TestBouncerEntry_ConstructionFailures/OperatorSettlesWithoutCarryOver` (F6): failed with `error = nil`.

No test covers the F3 text for Goal-Approval, the F5 open failure,
or the `OperatorSettles` branch that settles a recorded accept on a resume.

## Self-check

- fix-code-correctness, LOW, the spec and `doc.go` overstate the hold: fixed.
- fix-code-consistency, LOW, the `routeDecisions` docstring omits the hold: fixed.
- fix-code-consistency, LOW, the `motif-recipe.yaml` comment on `operator_settles_setting`: fixed.
- fix-code-consistency, LOW, the `ApproveDiscussion` comment in `shedrecipe/recipe.go`: fixed.
- fix-code-consistency, LOW, the spec and `doc.go` wording reads as if every such round is delayed: fixed, merged with the first line.
- fix-proposal, MEDIUM, the `routeDecisions` docstring states behaviour the code no longer has: fixed, merged with the second line.

## Disputed

## Deferred

## Handed to the parent

## Rulings
