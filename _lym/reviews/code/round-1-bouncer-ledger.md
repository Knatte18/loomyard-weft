---
round: 1
ledger:
  - key: farm-start-refuses-narrowed-while-listener-live
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: lift-narrowed-owed-read-lists-other-pairs-failed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: board-pusher-starts-from-narrowed-contrary-to-docs
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: lift-narrowed-skip-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tenderengine-docs-miss-errspawnskipped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings, none from an earlier round.
F1 (farm start) and F2 (owed read) and F4 (missing test) are gating design findings.
F3 (board pusher against the docs) and F5 (ErrSpawnSkipped docs) are consistency findings.
