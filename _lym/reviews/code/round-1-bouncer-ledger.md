---
round: 1
ledger:
  - key: pty-opener-duplicated-per-package
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: terminal-step-skips-test-off-linux
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
---

Round 1 raised two findings, both on the test support for the new terminal step.
The pseudo-terminal opener repeated one another package already held (F1),
and its non-Linux form skipped the whole broad test by design (F2).
The review raised nothing against the production change.
