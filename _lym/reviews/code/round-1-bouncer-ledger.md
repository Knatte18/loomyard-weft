---
round: 1
ledger:
  - key: code-landed-without-package-gain
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: hubreconcile-after-figure-missing
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, neither gating.
F1 defers to the parent a ruling on whether subtest gains count as real gain.
F2 asks for one measured after-change figure for `internal/hubreconcile` in the change description.
