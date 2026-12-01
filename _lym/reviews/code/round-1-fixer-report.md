---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The new fragment and the verb line condition the no-verb instruction on beam.autonomy being full or unreadable and name accept once it reads lower, since the brief can reach the arbiter after the level is lowered; the cause detail also drops its offer of both verbs. decideVerbs computes the mark itself, so no value is passed through renderDecisionDetail."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed condition (HardCap is 0 or AmendAllowance+1 < HardCap) leaves the equal case naming the perch cap alone, which loops the same way; the equal case names both keys."
  - id: F3
    disposition: fixed-differently
    reason: "The rows are in a new table, TestBouncer_HardCapAwaitsOperator, which calls the escalation directly. Through the AutoAccept table's Call, an unparseable ledger does not reach an escalation whose unread mark is false, so that branch would stay unpinned."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Only contracts/orchrole/orch-role.md changed. The arbiter stencil already states the bug-entry exception in the same bullet as its refusal sentence (contracts/stencils/loom/loom-template-arbiter.md:75-78)."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Code review round 1 — fixer report

## Changes

- F1: new stencil `bouncer-fragment-decide-operator`, registered in `contracts/stencils/stencils.go` and `markers_test.go` (the fact the fix left unverified: an embed variable and a registry row are needed).
  `renderEscalation` and `decideVerbs` use the operator wording for a marked round.
  The decision fragment's resume line applies only after a circling verb.
- F2: `bindingCapName` names `loom.review.amend_max_bounces`, the perch's cap, or both.
  `shedadapters` imports `reviewbudget`, which compiles and passes the gate.
- F3: `TestBouncer_HardCapAwaitsOperator`.
- F4: `awaitsOperator` marks a round whose review or earlier decision file does not read.
- F5: the operator text says the level is full or cannot be read.
- F6: the closed-scope notice and Reason name the bug-entry titles.
- F7: `orch-role.md` names the bug-entry exception in the code-review request paragraph.
- F8: `_lym/landing/summary.md` says blast radius `shed`, notes batten, and describes the F1 and F2 behaviour.
  `lym loom validate-description` passes.
- F9: `TestLoomArbiterSeam_AwaitsOperator`.
- F10: `TestGoDriver_RestartKeepsARecordedEscalationClass` is a table over the review-escalation and operator-step classes.
- F11: the `TestGoDriver_Settle` refusal row asserts both sent lines in order.
- F12: the arbiter question drops the clause that sends its reader to the parent.
- Gate repair: comments this round added that broke inside a sentence are now one sentence per line,
  in `contracts/stencils/stencils.go` and in `bouncer.go`, `bouncerdecision.go`, `doc.go` and `bouncer_escalation_test.go` under `internal/shedadapters`.
  Only comments changed.

The gate (`./internal/shedadapters ./internal/sheddriver ./internal/loomcli ./contracts/...`) passes.

### Red checks

Each failed with the covered code broken, and passes restored.

- `TestBouncer_HardCapAwaitsOperator`: removing the unread, live-red, review and earlier-decision branches, ignoring a ledger error, and naming only the perch cap failed the marked rows.
  Marking every ledger failed the clean row.
  Disabling the mark in `decideVerbs` and restoring the unconditional resume line failed the decision row.
- `TestBouncer_AutoAccept` (the awaits-operator row): disabling the operator fragment case, and separately keeping the offer of both verbs in the detail.
- `TestBouncer_DecisionEscalation`: removing the bug-entry wording from the notice and Reason.
- `TestStencils_TopLevelMarkers`: an unexpected marker in the new fragment.
  The row's expected marker list changed afterwards, when the fragment gained its slug marker.
- `TestLoomArbiterSeam_AwaitsOperator`: dropping the `Decision` gate, and separately the nil guard.
- `TestGoDriver_RestartKeepsARecordedEscalationClass`: dropping `ClassOperatorStep` from `ensureTracked`.
- `TestGoDriver_Settle` (the refusal row): leaving the whole error in the question, and separately dropping the text after the hand-back clause.

### Loosened checks

`TestBouncer_DecisionEscalation` now allows the closed-scope Reason to name `lym loom decision add`; the trailer is on commit `fd8e2c0c6`.

## Self-check

- fix-code-correctness, MEDIUM, the way-forward cut drops a later failure: fixed with own change (only the hand-back clause is removed).
- fix-code-correctness, MEDIUM, the marked brief forbids every verb after the level is lowered: fixed.
- fix-consistency, MEDIUM, the marked decision brief says both resume and do not resume: fixed.
- fix-consistency, LOW, the arbiter stencil says decide options name the verbs: fixed with own change (the brief names accept, the stencil is unchanged).
- fix-consistency, LOW, the `HardCap` and capped-fragment docs: fixed.
- fix-consistency, LOW, the `ScopeClosed` paragraph in `doc.go`: fixed.
- fix-proposal, MEDIUM, resume contradiction: fixed (duplicate of the consistency finding).
- fix-proposal, LOW, no verb after the level is lowered: fixed (duplicate).
- fix-proposal, LOW, the cut removes any way-forward clause: fixed (duplicate of the correctness finding).
- fix-affected-set, MEDIUM, resume contradiction: fixed (duplicate).
- fix-affected-set, MEDIUM, the cause detail still offers accept or continue: fixed.
- fix-affected-set, LOW, the `HardCap` doc: fixed (duplicate).
- fix-affected-set, LOW, the capped-fragment doc: fixed (duplicate).
- fix-affected-set, LOW, the code-review rubric and darn template say the record takes no new entry: fixed (both now speak of a correction).

## Disputed

## Deferred

## Rulings
