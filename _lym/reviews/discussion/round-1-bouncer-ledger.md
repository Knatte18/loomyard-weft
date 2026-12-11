---
round: 1
ledger:
  - key: non-starter-dobby-cannot-settle-reflection
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: land-handoff-second-friction-note-writer
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: note-scan-cannot-read-per-run-layout
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: reflection-record-and-start-order
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: failed-reflection-retries-without-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: land-friction-lock-wait-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: handoff-mark-after-goto-or-partial-copy
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: window-closed-predicate-misreads-goto
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: attach-exit-status-and-windows-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: detach-reaches-operator-terminals-unstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: handoff-placement-skips-runs-without-code
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: machine-start-named-as-predicate-reader
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: deploy-rationale-ignores-live-processes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised 13 findings, all open.

The findings fall in three areas.
The hub-level reflection (D4, D5) has gaps in who may settle it, how it scans notes, the order of record and start, and how a failure retries.
The hand-off of notes in Land (D2) has an unstated second writer, an unbounded lock wait, a weak mark and a wrong placement.
The window closing (D6) has a predicate that breaks after a goto, an unpinned detach behaviour and an unstated reach over operator terminals.
The deploy rationale (D1) leaves out processes that are still live.
