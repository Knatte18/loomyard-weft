---
round: 1
ledger:
  - key: hubs-filter-lost-on-refresh
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: panelrequest-lacks-layout
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: hub-guards-only-on-root-route
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: idle-bound-no-initial-time
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: state-token-written-before-bind
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: htmx-responsehandling-order
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gone-line-never-rehidden
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: testrun-unreachable-beforeexec-row
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: root-long-omits-view
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: testlisthubs-fixture-order
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: watchserver-file-unnamed
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 is the first round: eleven findings, all new and open.

- **Browser behaviour (cards 3 and 4):** the hubs filter is swapped into the clicked link and lost on the next tile refresh; `PanelRequest` has no layout to build the pushed URL from, and the panel's own `w` and `h` share the query; the `responseHandling` order is unstated; `#gone` is never hidden again after a re-exec gap.
- **Server guards and timing (cards 4 and 5):** the 404, 409 and 422 hub answers cover only `/h/<shortname>`; `lastRequest` has no initial value; the state file is written with a new token before the bind.
- **Tests and small items (cards 5, 6 and 7):** an unreachable `TestRun` row, an unstated fixture order in `TestListHubs`, `view` missing from `root.Long`'s module list, and an unnamed file for `unboundedWaitFiles`.

The htmx 2.0.4 behaviour behind several fixes is unverified, since the file is not yet vendored.
