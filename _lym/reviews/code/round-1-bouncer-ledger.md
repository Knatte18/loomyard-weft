---
round: 1
ledger:
  - key: start-install-guard-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fetch-first-fallback-misnames-cause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: start-script-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lymdirs-lock-previous-comments-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmpair-ssh-isolation-out-of-scope
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings, none BLOCKING.
The gating one is the missing test for the guard that keeps the start script from replacing the installed server while a server runs (F1).
The other four are LOW: misnamed causes in the fetch-first fallback (F2), a stale rendered script header (F3), stale `lymdirs` comments (F4), and an out-of-scope ssh isolation change in `TestFarmPair` (F5).
