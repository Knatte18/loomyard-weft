---
round: 1
ledger:
  - key: parent-wait-log-omits-absent-bound
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: absent-bound-reason-false-for-vanished-entry
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: wait-guard-dead-deadline-clause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cancel-no-giveup-log-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four LOW findings in `internal/kwinplace`, all about the parent wait:
the waiting line's stated end (F1), the wording of the absent-bound give-up reason (F2),
an untested clause in the wait guard (F3) and a missing assertion that a cancel logs no give-up (F4).
The review found the root cause named by the diff to be the defect the diff removes, and approved.
