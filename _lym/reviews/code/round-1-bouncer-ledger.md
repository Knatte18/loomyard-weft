---
round: 1
ledger:
  - key: beneath-walk-fails-open
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: beneath-opens-route-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: walk-timing-setup-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-claims-walk-early-stop
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: mode-restore-promise-unconditional
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: deep-path-row-breaks-macos
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings on the new walk beneath guarded directories.

- The walk reads empty output from a `find` that could not run as nothing writable (F1).
- Its mode-changing `opens` branch has no test (F2).
- The quoted timing omits its set-up (F3).
- The change description and the doc comments claim more than the code does on early stop and mode restore (F4, F5).
- The deep-path test row assumes Linux's path limit (F6).
