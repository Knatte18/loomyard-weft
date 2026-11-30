---
round: 1
ledger:
  - key: full-last-desktop-no-new-desktop
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: other-hub-windows-lose-zones
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: busy-script-lock-not-retried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-door-called-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: config-template-states-removed-caps
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: busy-placement-lock-retry-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: watch-hub-registration-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: window-command-moves-placed-window
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: run-end-during-window-command-ends-watch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: hub-handover-ends-watches
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: busy-lock-regrid-not-retried
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: replaced-window-desktop-grid-stale
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: package-doc-retile-counts-all-windows
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reedcli-header-omits-watch-window
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runproc-doc-omits-watch-role
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: watch-verb-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: create-desktops-failure-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: retile-home-lookup-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: duplicate-desktop-name-fallback-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: parent-deadline-across-retries-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: regrid-unsettled-window-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The open entries fall into these groups:

- Placement behaviour: no new desktop after a full last one, and a busy script lock that is not retried.
- The close watch: its lifetime across run end and hub hand-over, its regrid retry, a replaced window, and missing tests.
- Stale docs, config comments and the change description's merge door.
- Two rulings for the run's parent: other hubs' windows on a shared desktop, and the machine's window command after placement.
