---
round: 1
ledger:
  - key: crash-line-row-tautological-expected
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: newcommand-doc-misses-slot-poll
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two non-gating consistency findings.
F1 maps to `crash-line-row-tautological-expected`: a test row takes its expected closing line from the helper under test.
F2 maps to `newcommand-doc-misses-slot-poll`: a doc comment omits the slot poll that `seams` now carries.
Neither is gating, so the loop converged in its first round.
