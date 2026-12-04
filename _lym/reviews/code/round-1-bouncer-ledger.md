---
round: 1
ledger:
  - key: summary-warm-tree-gain-bound-unsupported
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-restore-inference-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings about the change description, both consistency-class text corrections whose replacement text the review gives.
F1 maps to `summary-warm-tree-gain-bound-unsupported`: the local figures do not bound a warm tree's gain.
F2 maps to `summary-restore-inference-overstated`: the restore paragraph states inferences firmer than the run records show.
