---
round: 1
ledger:
  - key: down-farm-probe-reason-not-in-gate-status
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: namespace-probe-error-path-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: probe-exit-5-untested
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: closed-port-non-timeout-error-misreported
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: closed-port-accepted-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1, first ledger.
F1 (`lym gate status` omits a refused farm's probe reason) and F3 (exit 5 of `lymfarm --probe` untested) await the parent's choice.
F2, F4 and F5 are local corrections the review's fix text already fixes.
