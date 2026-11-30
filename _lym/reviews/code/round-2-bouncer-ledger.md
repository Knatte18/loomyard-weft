---
round: 2
ledger:
  - key: full-last-desktop-no-new-desktop
    rounds: [1]
    status: resolved
  - key: other-hub-windows-lose-zones
    rounds: [1, 2]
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
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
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

Round 2 resolved the placement, close-watch, test-coverage, doc and merge-door findings of round 1.

Two keys stay open:

- `window-command-moves-placed-window`: the window command still runs after a window placed in a grid.
  The round 2 review records that the parent ruled the fix in scope, and that the code is unchanged on this point.
- `other-hub-windows-lose-zones`: a ruling for the run's parent on other hubs' windows on a shared desktop.
