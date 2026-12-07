---
round: 1
ledger:
  - key: bar-push-cache-stale-for-recreated-session
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: buttonless-session-toggle-clicks-dead
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: entered-session-does-not-wake-push
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: autonomy-word-mapping-untested
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: statusline-and-run-state-reading-left-out
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: no-before-after-load-report
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: call-time-split-inferred-not-measured
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: button-place-read-failure-never-retried
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-orch-dir-option-comment
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-autonomy-quietly-doc-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed the move of the tmux bar from polled jobs to a push from the watchdog.
The gating findings concern that push: what it remembers across a session's recreation, when it wakes for a new session, and whether the toggles it now draws can be clicked.
The two decision-class findings, on narrowed scope and the missing load report, need the run's parent.
