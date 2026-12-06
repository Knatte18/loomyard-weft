---
round: 2
ledger:
  - key: skip-by-design-resize-hook-test
    rounds: [1]
    status: resolved
  - key: skip-by-design-open-own-window-table
    rounds: [1]
    status: resolved
  - key: dropped-tier2-assertions-no-counterpart
    rounds: [1]
    status: resolved
  - key: reedcli-tier2-time-target
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: teardown-limits-loosened
    rounds: [1]
    status: resolved
  - key: watchdog-boot-signal-window
    rounds: [1]
    status: resolved
  - key: change-description-claims
    rounds: [1]
    status: resolved
  - key: cold-add-attribution-wiring-unpinned
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tautological-resize-hook-expectation
    rounds: [1]
    status: resolved
  - key: narrow-tests-fold-into-broad
    rounds: [1]
    status: resolved
  - key: stale-harness-doc-name
    rounds: [1]
    status: resolved
  - key: sandbox-suite-doc-stale-subtests
    rounds: [1]
    status: resolved
  - key: lifecycle-integration-header-stale
    rounds: [1]
    status: resolved
---

Round 1 raised 13 findings; round 2 resolved 11 and carried two.
`reedcli-tier2-time-target` (F1) remains: reedcli tier2 measured 19.6 s against the 15 s target, and the change description's after-figures predate the fix round.
Its class moved from `decision` to `design` once the parent ruled it in scope.
`cold-add-attribution-wiring-unpinned` (F2) remains at LOW: nothing pins the cold-boot value reaching `logColdAddAttribution`.
