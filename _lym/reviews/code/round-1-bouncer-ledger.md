---
round: 1
ledger:
  - key: gather-own-outcome-read-once
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gather-overdue-run-due-forever
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gather-unjoined-finalize-sibling-missed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: gather-run-reader-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: finalize-call-gather-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gather-exits-uncovered
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: row-visits-count-idle-gaps
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gather-pause-read-failure-silent
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: role-file-and-recipe-comments-omit-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: daemon-wakeups-list-omits-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised ten findings on the new batch wait in Finalize, all still open.
The substance is in the wait and its estimate: the caller's own outcome is read once, an overdue sibling never stops counting,
and a sibling at Finalize that has not joined is left out, with a reason in the change description that the review disputes.
The rest is missing tests, one silent error path and texts that do not name the wait.
