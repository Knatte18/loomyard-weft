---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed help sentence credits the split's larger total to the part that adds no dollars, and the proposed CostShare wording counts a session as unpriced in a model group whose own part is priced. Both texts now state what addRun and priceRun do. The optional test row was not added, since the finding is a text defect and not a coverage gap."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

Commit `15de17449`:

- F1: `internal/reportengine/doc.go`, the `CostShare` comment in `internal/reportengine/costsplit.go` and the `Long` help in `internal/reportcli/cost.go` say that a priced part adds its cost, that an unpriced part adds nothing, and that the split can total more than the cells.
- F2: the `Long` help and `internal/reportengine/doc.go` say that the split's mean is the group's known cost over every run it appears in, unpriced sessions included.
- F3: the `Short` help names the split by role and model.

Commit `ebf0f1763`, from the self-check:

- F1: the `CostShare` comment scopes the unpriced count to the sessions whose part in the group has unknown cost.
- F1: the help says the split can total more because a known cost still adds its dollars in a run the cells give no dollar figure.
- F3: the cost report paragraph of `docs/overview.md` describes the split.

No test was added or changed.
The gate on `./internal/reportcli` and `./internal/reportengine` passed after each commit's changes, and the comment lint passed.

## Self-check

- fix-code-correctness, LOW, `CostShare` comment overcounts the unpriced sessions of model groups: fixed (F1).
- fix-proposal, MEDIUM, help gives the wrong reason for the split totalling more: fixed (F1).
- fix-proposal, LOW, `CostShare` comment overcounts: fixed as a duplicate of the fix-code-correctness finding.
- fix-code-consistency, MEDIUM, `CostShare` comment overcounts: fixed as a duplicate of the fix-code-correctness finding.
- fix-code-consistency, LOW, `docs/overview.md` omits the split: fixed (F3).

## Disputed

None.

## Deferred

None.

## Rulings

None.
