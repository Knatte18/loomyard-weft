---
round: 2
ledger:
  - key: live-board-page-entry-account
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unregistered-refusal-names-set-auto
    rounds: [1]
    status: resolved
  - key: board-upsert-account-notice-stale
    rounds: [1]
    status: resolved
  - key: pin-wiring-hubgeom-untested
    rounds: [1]
    status: resolved
  - key: account-show-label-beam-account
    rounds: [1]
    status: resolved
  - key: hubgeom-doc-misses-task-account
    rounds: [1]
    status: resolved
  - key: absent-beam-docs-name-account-only
    rounds: [1]
    status: resolved
  - key: run-settings-docs-miss-task-account
    rounds: [1]
    status: resolved
---

Round 1 raised eight findings; round 2 resolved seven of them.
The one still open is the live board page: `Board.View` passes no beam modes to `buildView`, so the served page shows each entry's own account.
The parent ruled it in scope, so it is design work, and the review's fix text names the exact change, so it is mechanical.
