---
round: 2
ledger:
  - key: gather-own-outcome-read-once
    rounds: [1]
    status: resolved
  - key: gather-overdue-run-due-forever
    rounds: [1]
    status: resolved
  - key: gather-unjoined-finalize-sibling-missed
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gather-run-reader-untested
    rounds: [1]
    status: resolved
  - key: finalize-call-gather-unpinned
    rounds: [1]
    status: resolved
  - key: gather-exits-uncovered
    rounds: [1]
    status: resolved
  - key: row-visits-count-idle-gaps
    rounds: [1]
    status: resolved
  - key: gather-pause-read-failure-silent
    rounds: [1]
    status: resolved
  - key: role-file-and-recipe-comments-omit-wait
    rounds: [1]
    status: resolved
  - key: daemon-wakeups-list-omits-wait
    rounds: [1]
    status: resolved
---

Round 1 raised findings on the new batch wait in Finalize: its exits, its estimate of a sibling's arrival,
missing tests, a silent error path and texts that did not name the wait.
Round 2 reports all of them resolved but one.

The open one: a sibling in its Finalize row that has not yet joined the queue is not waited for,
and the change description gives a reason for this that the review finds false against the order of steps in `Finalize.Call`.
It was first classed `decision`; the parent ruled it in scope, and round 2 classes it `design`.

Round 2 also noted two points it did not raise as findings:
no test pins that the wait runs with the parent lock free,
and the wakeups background lists the deadline-bounded wait under "Unbounded waits".
