---
round: 1
ledger:
  - key: exit-relaunch-mark-survives-new-session
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: relaunch-dispatch-on-mark-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unused-note-failure-ends-watcher
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three design-class findings about the exit-relaunch mark.

- `exit-relaunch-mark-survives-new-session` (F1): `recordSessionID` takes a new session id for the same strand and keeps `State.ExitRelaunch`.
  Marked `design-wrong` because it changes the mark's lifecycle, and the review leaves open whether a resumed session keeps its id, so the finding text does not fully fix the result.
- `relaunch-dispatch-on-mark-untested` (F2): the branch on the mark lives in a closure inside `watchCmd` that no test runs.
- `unused-note-failure-ends-watcher` (F3): a failed slug read or note render stops a marked restart and ends the watcher.
