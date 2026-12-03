---
round: 1
ledger:
  - key: gated-notice-helper-unbounded-wait
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding, F1: `gatedRunWithNotice` waits on `noticeSent` with no bound,
so a send that sleeps on the run clock deadlocks the test instead of failing it.
The finding's fix is a bounded failsafe wait that reports an error.
It is below the gating threshold, and the loop converged in this round.
