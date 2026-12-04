---
round: 1
ledger:
  - key: research-before-state-unevidenced
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: research-nu1900-overclaim
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: research-local-build-skip-unlogged
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed one docs-only commit adding the farm C# offline research report and its index entry.
The figures hold; the findings are about claims the records do not carry.
F1 (`research-before-state-unevidenced`) asks the report to cite the failing before record and to state the 17.12.0 diagnosis as an inference.
F2 (`research-nu1900-overclaim`) narrows what `NU1900` shows.
F3 (`research-local-build-skip-unlogged`) narrows the local run's build-skip claim.
Each fix text names the replacement wording, so all three are mechanical.
