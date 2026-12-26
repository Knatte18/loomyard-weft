---
round: 1
ledger:
  - key: cleanup-removes-cache-under-run-granted-meanwhile
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: missing-dependency-held-parts-not-marked
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: go-module-name-glob-panic
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: readonly-directory-keeps-run-directory
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: remove-peer-holds-lock-blocks-grants
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: empty-order-leaves-files-used-after-order
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unlistable-peer-stops-trim-and-undercounts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: older-hub-ram-fallback-unreported
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: disk-root-outlives-farm-role
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: shared-wheel-removed-while-marker-lists-it
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: queued-request-granted-disk-after-off
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: identity-pruned-while-peer-files-remain
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-ram-emptying-counted-done
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: disk-orders-compare-location-pointers
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: setup-scripts-not-updated
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: stale-ram-root-docs-and-help
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: identity-of-peer-doc-says-caches
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: storage-note-names-one-cause
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: unasked-test-local-rename
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1: the review finds the two roots kept apart and grants weighing the disk root without walking it.
The open findings are mostly in the disk root's clean-up, both when it runs beside runs and in what it leaves behind.
Seven are gating (design, MEDIUM).
Two keys, `disk-root-outlives-farm-role` and `setup-scripts-not-updated`, ask the run's parent to pick between two options.
The review ran no test; its findings rest on reading the code.
