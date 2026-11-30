---
round: 3
ledger:
  - key: full-last-desktop-no-new-desktop
    rounds: [1]
    status: resolved
  - key: other-hub-windows-lose-zones
    rounds: [1, 2, 3]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: busy-script-lock-not-retried
    rounds: [1]
    status: resolved
  - key: merge-door-called-two-way
    rounds: [1]
    status: resolved
  - key: config-template-states-removed-caps
    rounds: [1]
    status: resolved
  - key: busy-placement-lock-retry-untested
    rounds: [1]
    status: resolved
  - key: watch-hub-registration-untested
    rounds: [1]
    status: resolved
  - key: window-command-moves-placed-window
    rounds: [1, 2]
    status: resolved
  - key: run-end-during-window-command-ends-watch
    rounds: [1]
    status: resolved
  - key: hub-handover-ends-watches
    rounds: [1]
    status: resolved
  - key: busy-lock-regrid-not-retried
    rounds: [1]
    status: resolved
  - key: replaced-window-desktop-grid-stale
    rounds: [1]
    status: resolved
  - key: package-doc-retile-counts-all-windows
    rounds: [1]
    status: resolved
  - key: reedcli-header-omits-watch-window
    rounds: [1]
    status: resolved
  - key: runproc-doc-omits-watch-role
    rounds: [1]
    status: resolved
  - key: watch-verb-wiring-untested
    rounds: [1]
    status: resolved
  - key: create-desktops-failure-untested
    rounds: [1]
    status: resolved
  - key: retile-home-lookup-untested
    rounds: [1]
    status: resolved
  - key: duplicate-desktop-name-fallback-untested
    rounds: [1]
    status: resolved
  - key: parent-deadline-across-retries-untested
    rounds: [1]
    status: resolved
  - key: regrid-unsettled-window-untested
    rounds: [1]
    status: resolved
---

Round 3 resolved `window-command-moves-placed-window`: the window command runs only for a window not moved into a grid.

One key stays open, `other-hub-windows-lose-zones`.
It is a ruling for the run's parent on whether other hubs' windows on a shared desktop count as lym's own.
