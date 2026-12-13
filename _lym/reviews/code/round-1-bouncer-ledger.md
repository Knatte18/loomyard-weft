---
round: 1
ledger:
  - key: partly-priced-session-dollars-misdescribed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: split-mean-denominator-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: short-help-omits-role-model-split
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three `consistency` findings, none gating.

- `partly-priced-session-dollars-misdescribed` (F1): a multi-model session with only some models priced adds those dollars and also counts as unpriced, while `doc.go`, the `CostShare` comment and the `report cost` help say otherwise. The fix is to correct the text and keep the code.
- `split-mean-denominator-undocumented` (F2): the split's mean divides by every run of the group and the cells' mean only by runs of known dollars, and the help and `doc.go` do not say they differ.
- `short-help-omits-role-model-split` (F3): the `Short` help of `report cost` does not name the split.
