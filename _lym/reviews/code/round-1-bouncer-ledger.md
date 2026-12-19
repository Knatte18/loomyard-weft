---
round: 1
ledger:
  - key: reexec-hold-bound-restarts-on-false-reading
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: hold-measurement-estimated-not-from-a-day-of-log
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: hold-log-lines-do-not-show-standing-time
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none of class design and none BLOCKING.

- The hold's bound restarts when the replaced-binary reading is false for one tick (a further deploy or a failed stat), so it can outlast the "at most" the docs and change description state. Whether the bound counts once per process or once per deploy is open and goes to the parent.
- The hold's duration was estimated from one morning's landing times, not measured from the log over a day as the Idea asks. The parent accepts that or asks for a board note to measure later.
- The hold's log lines do not show how long each hold stood.

No finding was relabelled.
