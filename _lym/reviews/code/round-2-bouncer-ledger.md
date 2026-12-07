---
round: 2
ledger:
  - key: bar-push-cache-stale-for-recreated-session
    rounds: [1]
    status: resolved
  - key: buttonless-session-toggle-clicks-dead
    rounds: [1]
    status: resolved
  - key: entered-session-does-not-wake-push
    rounds: [1]
    status: resolved
  - key: autonomy-word-mapping-untested
    rounds: [1]
    status: resolved
  - key: statusline-and-run-state-reading-left-out
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: no-before-after-load-report
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: call-time-split-inferred-not-measured
    rounds: [1]
    status: resolved
  - key: button-place-read-failure-never-retried
    rounds: [1]
    status: resolved
  - key: stale-orch-dir-option-comment
    rounds: [1]
    status: resolved
  - key: stale-autonomy-quietly-doc-reason
    rounds: [1]
    status: resolved
---

Round 1 reviewed the move of the tmux bar from polled jobs to a push from the watchdog.
Round 2 found the push, toggle-click, test and comment findings resolved.
The narrowed scope and the missing after-load figure stay open at LOW:
rulings `arbiter-r1-1469d0` and `arbiter-r1-458f2e` settle their substance, and the run's parent closes them.
