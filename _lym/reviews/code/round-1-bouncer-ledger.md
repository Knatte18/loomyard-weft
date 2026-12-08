---
round: 1
ledger:
  - key: failed-index-build-kept
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: event-driven-loop-and-profile-not-built
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: not-found-retry-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: cpu-improvement-claim-without-after-figure
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: stale-index-test-comments-name-retry
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cross-instance-test-describes-per-repo-index
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: absent-sha-step-allows-a-reindex
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: memory-claim-omits-object-cache
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unreadable-pack-dir-fails-objectless-reads
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: test-doc-names-removed-shared-lock
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 reviewed the change that shares one go-git object store per common git directory.
The gating findings concern the failure path of the pack index build and the lost test coverage of the retry.
One `decision` finding says the board entry's event-driven loop and CPU profile are not built, and its call belongs to the run's parent.
The rest are test comments, one loose assertion, change-description claims and a failure path for reads that need no object.
