---
round: 1
ledger:
  - key: confinement-wrong-root-plain-and-redfirst
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: lym-set-env-lost-at-tenter-boundary
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-merge-danger-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: drift-capture-moves-baseline-before-confine
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: config-read-error-no-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rename-check-tenter-failure-blames-tool
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: timeout-misses-program-group-without-namespaces
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: no-test-for-dropped-confinement-wiring
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings: none BLOCKING, three MEDIUM and five LOW.
The review found every Goal point built, and describes the findings as defects in how the wrap behaves, not as missing scope.

The two gating items are about what crosses into the tenter wrap: which root fills the worktree placeholder, and which of lym's own variables reach the wrapped child.
Both fixes change an interface, so their new text needs a fresh review.
The timeout item leaves a choice open between documenting the behaviour and refusing to run.
