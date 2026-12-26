---
round: 1
ledger:
  - key: killed-pusher-lacks-own-exit-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1: the diff gives a plain process killed at the deadline its own wait to leave `/proc`.
A pusher killed before the deadline still gets only the rest of the running wait, and the failure message then overstates how long it was given.
The finding was traced from the code, not reproduced. Its fix text states the local change to `waitForFixtureProcessesToExit` and its doc comment.
