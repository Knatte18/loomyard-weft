---
round: 1
ledger:
  - key: research-preamble-outcome-stale
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised one finding (F1).
The `outcome` in the preamble of `docs/research/arras-code-perch-yield.md` still says every starting profile runs the Code-Review perch for one round, which the diff makes false.
The board entry says `docs/research` stays as it is, so the review defers the choice to the run's parent: accept the gap, or edit the `outcome` value alone.
It is not gating. The review otherwise found the diff to make the change the board entry asks for.
