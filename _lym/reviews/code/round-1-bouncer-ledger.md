---
round: 1
ledger:
  - key: verify-budget-counts-farm-pauses
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-pause-limit-doc-per-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: status-spec-lacks-farm-note
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: marker-reader-docs-omit-farm-state
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the review finds that the change does what the goal asks. Four findings are open.

The gating one is the verify budget clock, which runs through the farm pauses (`internal/loomshed/verifygate.go`). Its fix changes what the budget counts, so the new text needs a fresh review.

The other three are documentation: the four-hour limit is per check in `docs/gate-farm.md`, the status spec lacks the farm rendering, and three doc comments on marker readers omit the farm state.
