---
round: 1
ledger:
  - key: loomcli-slow-test-step-account
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pair-load-gap-figure
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: percentage-bands-omit-cuts
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three findings, all on the text of the re-measurement report, two of them also touching the change description.
The gating one is the account of the slow `internal/loomcli` tier1 test.
The review found the report's measured figures in the per-package table consistent with the recorded calls.
