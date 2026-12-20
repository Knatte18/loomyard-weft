---
round: 1
ledger:
  - key: flow-step-name-misdescribes-task-pair-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beam-hub-flow-doc-lists-pause-entries
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: deploy-state-doc-states-tautology
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three wording findings in the test files of `internal/adoptcli`: one step name (F1) and two doc comments (F2, F3).
Each finding text gives the replacement, so each fix is mechanical.
None is gating, and the loop converged in this round.
