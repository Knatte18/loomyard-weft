---
round: 1
ledger:
  - key: tracked-skip-step-name-says-task-pair
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: separate-hub-groups-gated-behind-other-hub
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings and nothing gating.

- `tracked-skip-step-name-says-task-pair` (F1): rename the step and extend the `checkSkipsTrackedVSCode` doc to say the pair is a marked beam without an origin record.
- `separate-hub-groups-gated-behind-other-hub` (F2): ungate `SubdirectoryAnchor` and move the clone `--reset` check ahead of the first gated step, with its doc line and the change summary to match.
