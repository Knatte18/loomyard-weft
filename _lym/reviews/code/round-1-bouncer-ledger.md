---
round: 1
ledger:
  - key: budget-alert-names-hub-container
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1: one finding.
The tenter budget alert names the reading hub by its container directory (with the `-LYMHUB` suffix) instead of the hub name, and the test fixture's suffix-less `HubRoot` hides it.
The review gives the exact correction to the code and the fixture.
