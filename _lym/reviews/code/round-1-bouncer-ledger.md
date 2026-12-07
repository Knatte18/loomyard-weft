---
round: 1
ledger:
  - key: budget-halt-names-stale-routed-stuck
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: status-spec-omits-routed-reason-and-halt-clause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings.
The gating one is that `routedInCause` in `internal/shedengine/run.go` scans past the entry that began the row's current visit and can name an older Stuck.
The other is that `contracts/specs/loom-status-spec.md` describes neither the routed Stuck's `reason` nor the budget halt's cause clause.
