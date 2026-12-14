---
round: 1
ledger:
  - key: addressing-rule-line-lacks-own-orch-exception
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: inject-to-own-orch-excluded-without-ruling
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: inject-refusal-unfollowable-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tent-exits-entry-lost-daily-bound
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round) converged with four open findings and nothing gating.

- `addressing-rule-line-lacks-own-orch-exception` (F1) and `tent-exits-entry-lost-daily-bound` (F4) are local wording corrections in the pattern texts.
- `inject-to-own-orch-excluded-without-ruling` (F2) waits for the parent's ruling on whether an inject into the own hub's orch is part of the exception. It is marked `design-wrong` because a ruling that lets the inject through would change a decision.
- `inject-refusal-unfollowable-way-forward` (F3) is a local change to a refusal text and its test row, moot if that ruling lets the inject through.

The review rejected one candidate: that `post --interrupt` from a tented privileged sender opens something by stopping the orch's turn.
