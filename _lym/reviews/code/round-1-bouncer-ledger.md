---
round: 1
ledger:
  - key: network-gate-rows-pass-on-leftover-gate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: test-header-overstates-per-step-reset
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings against the fold of the `internal/tendercli/cli_test.go` tests onto a shared hub.

- `network-gate-rows-pass-on-leftover-gate` (F1): in `TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub`, the process-wide gate installed by one row survives into the next.
  The rows `HubScopeIgnoresTaskSlugEntry` and `HubScopeHeldByHubEntry` can therefore pass when their own install fails silently.
  The review marks its proposed decoy-gate fix as partly unverified.
- `test-header-overstates-per-step-reset` (F2): the file header claims every step resets the pause record state it asserts on, while the pause flow steps build on the earlier record.
