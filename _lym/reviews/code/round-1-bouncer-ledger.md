---
round: 1
ledger:
  - key: removed-timers-also-bounded-blocked-send
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: testmux-unbounded-delivered-waits
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: receive-test-unbounded-finished-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pipedial-answer-writes-unbounded
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, with no earlier ledger.
F1 is the gating finding: two tests lost their 10-second timers, which also ended a blocked farm send.
F2 and F3 are unbounded test waits, and F4 is the unbounded write in pipeDial.
Each fix is spelled out in the finding text, so all four are mechanical.
