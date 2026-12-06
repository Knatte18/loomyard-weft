---
round: 1
ledger:
  - key: skip-by-design-resize-hook-test
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: skip-by-design-open-own-window-table
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: dropped-tier2-assertions-no-counterpart
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: reedcli-tier2-time-target
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: teardown-limits-loosened
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: watchdog-boot-signal-window
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: change-description-claims
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cold-add-attribution-wiring-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tautological-resize-hook-expectation
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: narrow-tests-fold-into-broad
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-harness-doc-name
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: sandbox-suite-doc-stale-subtests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lifecycle-integration-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised 13 findings; none has a prior ledger.
Keys map to F1 through F13 in order.
The gating ones are the two Windows skip-by-design findings (F1, F2) and the dropped tier2 assertions (F3).
F4 awaits the parent's ruling on the reedcli tier2 time target.
