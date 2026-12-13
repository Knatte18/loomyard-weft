---
round: 1
ledger:
  - key: triage-agent-drafts-still-wait-at-full
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: release-ignores-bundled-fixes-project-level
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: same-step-release-bypasses-project-rule
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: line-waits-stale-at-settling
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: wait-on-note-that-yields-no-task
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: module-waits-can-close-cycle
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: board-config-load-error-unwrapped
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: mixed-reading-line-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings, all still open.

The same-step release at `full` differs from the draft offer in two ways: it reads the release level at the note's own chain, not at the bundled-fixes project's, and it skips the offer's project rule.
The waits the line names can be stale when the orch settles the task, are undefined for a note that yields no task, and can close a dependency cycle.
The smaller items are an unwrapped board config load error and an untested mixed-reading line.

One question waits on the run's parent: whether drafts made by the triage agent at `full` keep the draft offer, or reach the orch with the same release ask.
