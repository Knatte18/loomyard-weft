---
round: 1
ledger:
  - key: carried-extra-toolchains-wiring-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
---

Round 1 (the first round, so there is no prior ledger) found one issue. The farm run's extra
toolchains travel back on `farmwire.RunResult.ExtraToolchains` and are copied into
`tierResult.farmExtraToolchains` at `internal/gatecli/farmattempt.go` (runFarmAttempt) and filled
at `internal/farmserve/runner.go` (runRequest). No test runs either copy: `TestFailOnCarriedToolSkips`
feeds the field by hand. The suggested fix is a tier-0 row in
`TestRunFarmAttemptJudgesOnTheCallersSide` whose stub lease returns a RunResult with one extra
toolchain, asserting that the field carries it. It is a local addition whose shape the finding
already spells out, so it is filed as mechanical.
