---
round: 1
ledger:
  - key: halt-kind-persistence-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: timing-report-landing-rerun-settler
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cancelled-status-keeps-halt-kind
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three findings.
F1 (`halt-kind-persistence-untested`) is the only gating one: the engine's write and clears of `halt_kind` have no test.
F2 (`timing-report-landing-rerun-settler`) is `settlerOf` in `internal/reportengine/timingstops.go` missing the landing re-run settle action.
F3 (`cancelled-status-keeps-halt-kind`) is `FinishCancel` leaving `halt_kind` on a cancelled status.
All three carry local fixes whose text the findings already state.
