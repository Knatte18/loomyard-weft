---
round: 1
ledger:
  - key: deadline-line-retry-spacing-from-attempt-start
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: deadline-line-retry-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: deadline-notice-pause-deferral-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: deadline-line-time-left-stale
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: deadline-not-rewarned-after-deadline-moves
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: overview-notice-list-omits-deadline-notice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: deadline-notice-empty-limit-key-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: deadline-notice-failing-notifier-untested
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 reviewed the run deadline notice: a parent notice plus a line typed into the session when the deadline is within the lead.

The gating findings are in `internal/shuttleengine/deadline.go` and `deadline_test.go`.
The retry spacing for the typed line ran from the start of an attempt, so a busy session could hold the wait loop in the send's idle wait.
The retry, its spacing and the pause deferral had no test row.

The other findings are a stale time-left value in the typed line, no second warning after a pause or sleep moves the deadline,
a notice list in `docs/overview.md` that omits the new notice, and missing rows for an empty `LimitKey` and a failing notifier.
