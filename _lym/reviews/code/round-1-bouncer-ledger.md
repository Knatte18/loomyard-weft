---
round: 1
ledger:
  - key: after-figures-not-from-branch-tip
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
---

Round 1: one finding.
F1: the after figures in `_lym/landing/summary.md` come from a tier2 farm run of the tree before the last commit, while the board entry's Measure section asks for one tier2 farm run on the branch tip.
The named fix is to run that call on the tip, put its figures in the table, and remove the text about the earlier tree.
The review found no design defect in the test folding.
