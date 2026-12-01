---
round: 1
ledger:
  - key: done-write-stand-in-forbidden
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: owed-return-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: on-origin-landing-skip-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: done-write-negative-side-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: record-landing-origin-check-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: settle-refused-reports-cleared-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, all open.
F1 is a BLOCKING test stand-in for the board module's done-write error.
F2 to F5 are coverage gaps in `TestParentPush`: the owed return, the on-origin skip, the not-found check's negative side and `RecordLanding`'s origin conjunct.
F6 is a LOW misleading log from `SettleRefused` after a cleared refusal.
