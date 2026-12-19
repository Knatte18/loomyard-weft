---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed single errors.Join return at the end would drop lagErr on the unchanged-state early return, so a file that does not parse would not fail the step there; that path returns lagErr, and the other error returns after the lag read join it."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed \"once for each lag line\" promises more than the code does, since an earlier line that returns after another is posted again; the text says the line posts each time it changes."
  - id: F3
    disposition: fixed
---

## Changes

- F1, `internal/dobbyengine/tenterpolicy.go` (fixed differently): `watchTenterPolicy` reads the state before the lag.
  A failed lag read keeps the lag line last recorded, still posts the change line and returns its error.
  The doc comment says so.
- F1, `internal/dobbyengine/tenterpolicy_test.go`: the row `AFailedLagReadPostsNothing` became `AFailedLagReadStillPostsTheChange`.
  The row `AFailedLagReadOfAnUnchangedPolicyKeepsTheLagAndFails` covers the early return and the kept lag memory.
  Red checks: the first row failed on the unfixed code (nothing posted, digest still `a`).
  The second failed with the early `return lagErr` replaced by `return nil` (no error returned).
- F1 and F2, `_lym/landing/summary.md`: it states the failed-lag-read behaviour and when the line posts; `lym loom validate-description` passes.
- F2, `internal/dobbyengine/doc.go` and the `tenterpolicy.go` header (fixed differently): the line posts each time it changes.
- F3, `internal/dobbyengine/tenterbudget.go`: the `tenterBudgetLine` doc names the event's time.

`lym gate test --guards ./internal/dobbyengine` and `lym loom lint-comments` pass on the final tree.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (F2 wording "once for each lag line" overstates the dedupe): fixed with the wording "each time the lag line changes".

## Disputed

## Deferred

## Handed to the parent

## Rulings
