---
round: 1
ledger:
  - key: orch-no-rule-for-fixer-plan-write-handback
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: stalemate-route-names-verb-code-review-refuses
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: stalemate-rounds-zero-doc-stale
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
  - key: blocking-gating-condition-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unreadable-review-path-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: doc-go-causal-clause-misplaced
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger to carry forward.
Seven findings are open: F1 and F2 at MEDIUM, F3 to F6 at LOW and F7 at NIT.
Only F5 and F6 are `design` class, and both are LOW, so none gates.
