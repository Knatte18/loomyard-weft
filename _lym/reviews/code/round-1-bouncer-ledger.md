---
round: 1
ledger:
  - key: operator-agent-session-waits-for-room
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fresh-fallback-and-retries-skip-room-wait
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pause-begun-during-room-wait-not-honoured
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: concurrent-launches-share-one-reservation
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: claude-accounts-doc-misses-launch-waits
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tautological-expected-model-in-launchroom-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: held-start-takes-no-stop
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
---

Round 1 raised seven findings: F1 to F3 at MEDIUM design, F4, F6 and F7 at LOW design, F5 at LOW consistency.
Keys map to F1 to F7 in order.
No prior ledger existed.
