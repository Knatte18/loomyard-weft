---
round: 1
ledger:
    - key: configreg-test-pins-old-shuttle-localdenied
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: refused-shuttle-config-runs-unconfined
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
---
Round 1 raised two findings.

`configreg-test-pins-old-shuttle-localdenied` (F1): `shuttle.tenting` is now classified as confinement, but the `wantLocalDenied` entry for shuttle in `internal/configreg/configreg_test.go` was not updated, and the test fails.
The finding fixes the exact replacement line.

`refused-shuttle-config-runs-unconfined` (F2): `gateConfinement` and `operatorLaunchInTenter` fall back to unconfined on any shuttle load error, so a refused worktree `shuttle.yaml` still turns tenting off for gate calls and `lym claude`.
The choice is between failing closed in code and narrowing the claim in the research documents.
