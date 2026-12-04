---
round: 1
ledger:
  - key: scenario-env-created-after-bootstrap-teardown
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised F1 only: in `TestSmokeStatusStrandAcrossDriverSeeds` each scenario creates its account env after `registerBootstrapTeardown`.
Cleanup order then removes the temp dirs before the teardown kills the Go driver, so a late write can fail the `TempDir` cleanup.
The fix is a line move per scenario, fully specified by the finding text.
