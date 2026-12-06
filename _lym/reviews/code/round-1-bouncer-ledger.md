---
round: 1
ledger:
  - key: depends-missing-cost-line-exemption
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: stencil-drops-tell-operator-edge
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: unreadable-run-in-flight-no-log
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-sibling-removed-no-row
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-merge-rule-sketch-scope
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cost-line-sum-at-filing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: depends-missing-ignores-board-edges
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, none BLOCKING.
F3 and F4 are the gating ones (`design`, MEDIUM).
F1 is a `decision` finding the fixer defers to the run's parent.
No earlier ledger exists, so nothing carries forward.
