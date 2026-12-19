---
round: 1
ledger:
  - key: default-reprompt-line-unasserted
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: codex-creel-stub-text-file-busy
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: after-figures-stale-tree
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: claude-hook-table-windows-coverage
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: startup-flow-dismissed-capture-ambiguous
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: inventory-misses-builder-new-homes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: data-only-test-wrappers-remain
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: session-flow-writes-unexported-panecwd
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings, all open (F1 to F8 in order of the entries above).
The gating two are the unasserted default re-prompt line and the codex stub race.
The Windows coverage entry is a choice the review leaves to the run's parent: accept the loss, or move the process check into a `!windows` file so the table compiles everywhere.
The review's rejected items: the dropped `ValidateBatchingNudge` rows, any behaviour change from the moved production rules, and a broken Windows test build.
