---
round: 2
ledger:
  - key: probe-failure-counts-as-repeat
    rounds: [1]
    status: resolved
  - key: bisection-probe-no-flow-test
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: probe-runs-package-whole
    rounds: [1]
    status: resolved
  - key: doc-whole-verify-never-twice
    rounds: [1]
    status: resolved
  - key: gate-slot-background-stale-rerun
    rounds: [1]
    status: resolved
  - key: probe-test-repins-parsing
    rounds: [1]
    status: resolved
---

Round 1's probe-repeat BLOCKING, the whole-package probe, the doc clause, the stale background line and the probe test's re-pinned parsing are resolved in round 2.
The one open key is `bisection-probe-no-flow-test`: no test drives `gateChainCommit` with a non-empty probe, and the code has no seam for it.
The fix is either a seam on the batch gate's verify plus one `bisectBatch` test, or a `No test seam` record from the run's parent, so it changes an interface and needs a fresh review.
