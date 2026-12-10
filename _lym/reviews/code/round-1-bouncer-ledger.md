---
round: 1
ledger:
  - key: set-help-layer-lym-misaligned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger carries forward.
The review raised one finding, F1. When the diff removed the `--layer operator` lines from the `set` verb's Long help in `internal/heddlecli/verbs.go`, it also dropped one space from the `--layer lym` line, which now starts one column left of the other flag descriptions.
The finding text names the exact fix: add one space.
Nothing in the round is gating, and the loop converged.
