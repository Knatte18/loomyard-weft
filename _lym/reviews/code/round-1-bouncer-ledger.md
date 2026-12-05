---
round: 1
ledger:
  - key: report-scope-board-parent-unfilled
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: run-notices-carry-no-class-or-delivery
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: finalize-notice-names-operator-only-keys
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: batched-landing-fallbacks-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: sketch-line-tagged-landing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: older-memory-unlanded-recorded-landing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: report-flush-config-failure-silent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hub-events-background-append-contract
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-less-than-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised nine findings, F1 to F9 in the order of the ledger, none recurring.
F1, F3 and F4 gate as `design` at MEDIUM; F2 is a MEDIUM `scope` finding.
The rest are LOW.
