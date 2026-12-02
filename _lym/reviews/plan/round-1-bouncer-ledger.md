---
round: 1
ledger:
  - key: runprofile-redeclares-motif-module
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: card4-search-misses-loomcli-sites
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: card8-failed-walk-uses-hubwide-drift
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d5-editor-save-accepts-old-name
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: card6-moved-lines-omit-file
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card6-dry-run-reports-moved-and-removed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: card4-bundles-prose-only-targets
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
---

Round 1 raised seven findings, F1 to F7, in the order of the ledger.
F1 (BLOCKING) and F2 (design, MEDIUM) gate.
F4 needs a parent ruling on whether editor saves at the worktree and default layers refuse a moved-away key.
No key has recurred, since this is the first round.
