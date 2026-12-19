---
round: 2
ledger:
  - key: reexec-hold-bound-restarts-on-false-reading
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hold-measurement-estimated-not-from-a-day-of-log
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hold-log-lines-do-not-show-standing-time
    rounds: [1]
    status: resolved
---

Round 1 raised three findings, none design-class and none BLOCKING.
The arbiter then ruled on the two open decisions.

- Restart on a false reading: ruling `arbiter-r1-de2c62` keeps the hold logic, so the bound applies per deploy.
  In round 2 the doc comments, `doc.go`, the change summary and a test row for a false reading at minute four were still to be done.
- Measurement: ruling `arbiter-r1-ef7bb3` accepts the one-morning estimate and the five-minute bound.
  In round 2 the summary still lacked the sentence saying the figures cover one morning.
- Log lines showing standing time: resolved in round 2.

No finding was relabelled.
