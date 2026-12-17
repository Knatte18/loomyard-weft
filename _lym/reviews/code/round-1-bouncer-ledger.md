---
round: 1
ledger:
  - key: sandbox-child-stop-reported-as-rerun
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overview-broker-verb-lists-miss-broker-sandbox
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: drift-defer-smoke-step-passes-without-child
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with three findings, all open.

- `sandbox-child-stop-reported-as-rerun` (F1, gating): when the daemon's context ends, `Run` in `internal/sandboxhub/runner.go` tells the caller to re-run a write that may have landed, or answers status -1 without naming the stop.
- `overview-broker-verb-lists-miss-broker-sandbox` (F2): two verb lists in `docs/overview.md` leave out `broker-sandbox`.
- `drift-defer-smoke-step-passes-without-child` (F3): the drift defer subtest only asserts that two refusal strings are absent.
