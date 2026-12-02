---
round: 1
ledger:
  - key: live-board-page-entry-account
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: unregistered-refusal-names-set-auto
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: board-upsert-account-notice-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pin-wiring-hubgeom-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: account-show-label-beam-account
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hubgeom-doc-misses-task-account
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: absent-beam-docs-name-account-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: run-settings-docs-miss-task-account
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings, F1 to F8 in the order above.
F2 and F4 are the gating design findings.
F1 is a decision for the run's parent: accept the live page's gap or build the resolved cell into `Board.View`.
The rest are consistency fixes to a notice, a label and docs.
