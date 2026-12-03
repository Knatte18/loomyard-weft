---
round: 1
ledger:
  - key: farmbar-doc-false-reason
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: plain-root-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings and no prior ledger exists.
`farmbar-doc-false-reason` is F1: the `farmBar` doc comment's reason for the plain-worktree bar does not match the code.
`plain-root-wiring-untested` is F2: no test breaks when `plain: plainRoot != ""` is dropped from `runTest`.
Neither is gating, so the loop converges.
