---
round: 1
ledger:
  - key: interrupted-batch-owner-bits-doc
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: check-doc-per-entry-cost
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two doc comment findings on the batched write probe.

- `interrupted-batch-owner-bits-doc` (F1): the `probeScript` and `Confinement.Check` doc comments should say a killed check can leave owner bits added on every entry of the batch under test. The script stays unchanged.
- `check-doc-per-entry-cost` (F2): the `Confinement.Check` doc comment should state one open and two mode changes within a batch's `chmod` runs for each read-only loose object.
