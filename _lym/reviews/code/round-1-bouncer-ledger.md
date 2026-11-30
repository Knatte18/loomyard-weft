---
round: 1
ledger:
  - key: fabric-test-code-net-growth
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: dirty-paths-read-after-replay-locks-released
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: engine-stops-push-retry-loop
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: core-tables-miss-verdict-branches
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: run-fsm-background-names-moved-test-old-package
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: weft-pull-warning-logged-late
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: moved-heddle-replay-rows-assert-less
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-name-scan-misses-bolt-pull-readers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-removal-test-comment-outdated
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: duplicate-first-outcome-lookup
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opens every key; no earlier ledger exists.

The gating items are the net growth of fabric's test code, the lock scope of the dirty-path re-read,
the engine deciding when the push retry loop stops, and the unpinned core-table branches.
The test-size item and the table-coverage item pull against each other: rows added for coverage count toward the size.
The test-size fix is marked `design-wrong` because the finding leaves what to cut open
and does not verify that a net shrink is reachable, so its result needs a fresh review.
The push-retry fix adds an outcome class to the core's contract.
