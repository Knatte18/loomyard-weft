---
round: 2
ledger:
  - key: test-toolchains-flag-name-declared-twice
    rounds: [1, 2]
    status: resolved
  - key: shared-build-store-not-built
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: serving-run-live-lock-unpinned
    rounds: [1, 2]
    status: resolved
  - key: store-lock-wait-unpinned
    rounds: [1, 2]
    status: resolved
---
Round 1's flag-name, serving-lock and store-lock findings are resolved in round 2: one named constant for the flag, and a test for each lock.
The shared build store stays open as a `decision` finding for the run's parent, since the diff shares the toolchain parent only and no added entry narrows the goal.
