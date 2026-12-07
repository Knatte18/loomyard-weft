---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "As proposed, except that the row's own Done and skip entries end the scan too. The proposed skip rule (own entries with empty RoutedTo and not a goto) would pass over them, against the same fix key's statement that a Done or a skip returns no clause."
  - id: F2
    disposition: fixed
---

# Fixes

## F1

- `internal/shedengine/run.go`: `routedInCause` names only the Stuck that brought the run into the halting visit.
  It skips the row's own entries that route nowhere, except its goto, Done and skip entries (the difference from the proposal, see the frontmatter).
  The first entry left is the arrival.
- The `routedInCause` and `ReasonBounceBudgetExhausted` comments, the package doc in `doc.go` and the two bullets in `_lym/landing/summary.md` say the same.
  `lym loom validate-description` passes.
- `internal/shedengine/run_routing_test.go`: `TestRun_BudgetHaltNamesTheStuckThatRoutedThere` is now a table.
  It holds the original case, the proposed goto case and a third row for the skip of the row's own halt, which no proposed row covered.
- Red checks, both run through the tier 0 gate with a filter on that test:
  - With the goto condition removed, `GotoAfterTheStuck` failed: the halt named Fix's reason.
  - With the stay-in-visit skip disabled, `RowsOwnHaltAfterTheStuck` failed: the halt named no cause.
  - Both breaks were restored, and the package's tier 0 run passes.

## F2

- `contracts/specs/loom-status-spec.md`: the `error` comment describes the budget halt's cause clause, and the `history` comment describes the routed Stuck's `reason`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `doc.go` still stated the unconditional rule: fixed.
- fix-affected-set: LOW, the same `doc.go` sentence: fixed.
- fix-proposal: no findings.

# Disputed

# Deferred

# Rulings
