---
round: 1
ledger:
  - key: lone-note-no-proposal-below-full
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: lone-note-depends-on-escalates-every-line
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: docs-claim-every-group-becomes-task-at-every-level
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-only-wording-applies-to-group-of-one
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened four keys, all from letting a lone note become a task on the line that lists it.

- The proposal wording below `full` speaks of bundles only, which the new split no longer makes cover a lone note (F1).
- A lone note carrying `depends_on` now reaches the guard on every line and is escalated each time (F2).
  Its fix changes how such a note is handled, so it needs a fresh review.
- The overview, README and template.yaml sentences claim a task on the line at every level and for every note (F3).
- Several steps are still worded for a merge only (F4).
