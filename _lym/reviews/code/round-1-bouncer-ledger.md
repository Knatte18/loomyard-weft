---
round: 1
ledger:
  - key: add-doc-loses-error-contract
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: summary-size-table-after-counts-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pushweft-unaffected-subtest-pins-test-helper
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none design-class and none BLOCKING.
F1 maps to `add-doc-loses-error-contract`, F2 to `summary-size-table-after-counts-stale`, F3 to `pushweft-unaffected-subtest-pins-test-helper`.
Each fix text names its exact edit, so all three are mechanical.
