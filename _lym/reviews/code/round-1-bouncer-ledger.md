---
round: 1
ledger:
  - key: lacked-window-drop-waits-for-reset
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-dropped-window-equals-reset-window
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: accounts-doc-old-absent-window-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: sibling-test-stubs-text-file-busy
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: forklock-commit-unexplained
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: drop-boundary-test-row-missing
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 opened six findings (F1 to F6 in the order listed above).
The main open question is whether `mergeUsage` may wait for a lacked window's reset before dropping it, where the Scope text says to drop it when a fresh reading carries none.
The review leaves that to the run's parent.
The rest are corrections to the change description, the user reference and the tests.
