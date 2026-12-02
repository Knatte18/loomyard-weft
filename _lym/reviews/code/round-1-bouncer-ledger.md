---
round: 1
ledger:
  - key: headline-overclaims-run-table
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: sixteen-minute-explanation-contradicts-run-2
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-misstates-run-4-environment
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: research-index-misses-new-report
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four consistency findings on a one-file documentation change.
F1 maps to `headline-overclaims-run-table`, F2 to `sixteen-minute-explanation-contradicts-run-2`,
F3 to `summary-misstates-run-4-environment`, and F4 to `research-index-misses-new-report`.
None gates, so the loop converged in round 1.
