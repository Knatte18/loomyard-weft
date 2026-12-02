---
round: 1
entries:
  - key: configreg-machine-key-test-stale
    status: closed
    finding: F1
    reason: "Commit 21bfc731b makes wantMachineKeys for gate in internal/configreg/configreg_test.go hold farm.tier_parallel in sorted order; go vet passes."
  - key: farm-after-redial-test-handwrites-state
    status: closed
    finding: F2
    reason: "Commit 5388fee40 rewrites TestFarmAfterRedial in internal/gatecli/farmchoice_test.go onto a scriptedLeaser; no state.WriteJSON, farmlisten or lymtemp use remains and go vet passes."
---
