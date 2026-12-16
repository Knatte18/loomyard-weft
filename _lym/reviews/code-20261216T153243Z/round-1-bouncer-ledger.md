---
round: 1
ledger:
  - key: short-keepwarm-cap-unmeasured-margin
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1: F1 says the short keep-warm cap was cut from 5 s to 3 s without a measured time-to-answer under load. The fix is to measure the answer time under a loaded tier2 run, record the figure in the cap's comment, and raise the cap if less than about 1 s of margin remains. The package's alone run of 59.4 s leaves only 0.6 s of budget. Everything else in the review checked out.
