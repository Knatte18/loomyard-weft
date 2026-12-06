---
round: 1
ledger:
  - key: build-stamp-hand-written-stand-in
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: dobbyruns-pause-record-read-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: hubslots-tier0-no-counting-row
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: speed-goal-not-met
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: single-serial-template-claim-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings.
F1 is the hand-written build stamp, F2 the unpinned pause-record read, F3 the missing tier0 counting row, F4 the unmet speed goal, F5 the false single-serial-template claim.
F4 is deferred to the run's parent.
