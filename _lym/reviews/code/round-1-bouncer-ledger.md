---
round: 1
ledger:
  - key: plan-lenses-undefined-fan-late-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: plan-lenses-nonstring-refusal-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings and no previous ledger exists.
F1 maps to `plan-lenses-undefined-fan-late-refusal`: an undefined fan in `tapestry.plan.lenses` is refused only at Plan-Write.
F2 maps to `plan-lenses-nonstring-refusal-way-forward`: the non-string refusal names only `tapestry.yaml` as a source.
Neither is gating, so the loop converges.
