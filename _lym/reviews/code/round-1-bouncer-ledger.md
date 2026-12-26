---
round: 1
ledger:
  - key: replay-clear-recur-refused-after-label-change
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: skipped-midnight-breaks-daily-period
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: unreadable-filing-time-shows-year-one
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: import-and-fold-refuse-chore-label
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: raddle-part-accepts-chore-type
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hubview-type-select-offers-chore
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: filerecurring-seam-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-get-help-omits-recur-keys
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docstrings-name-other-functions
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the reviewer found that the diff makes the change the amended entry asks for, with nothing blocking.
One merge case gates: a local clear of `recur` is dropped on replay when origin changed the chore's labels.
Eight LOW findings cover period dating, listing output, other surfaces that now meet the `chore` type, and comment and help text.
The review reports `lym gate test` passing in tier0 for the packages it names, and no higher tier run.
