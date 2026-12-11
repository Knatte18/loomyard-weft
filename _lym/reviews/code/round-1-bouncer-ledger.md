---
round: 1
ledger:
  - key: escalation-settled-check-ignores-stop-identity
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: late-accept-walks-to-older-bouncer-row
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: orch-role-text-omits-settled-answer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, two of them gating.

- `escalation-settled-check-ignores-stop-identity` (F1): the forward's settled check compares the run's state and not the stop the escalation names.
  Its fix widens `Deps.RunState` and reverses the change description's state-only decision.
- `late-accept-walks-to-older-bouncer-row` (F2): a late `circling accept` can be answered as settled for an older Bouncer row.
  Its fix stops the history walk at the newest Bouncer row.
- `orch-role-text-omits-settled-answer` (F3): the orch role text does not name the new settled answer.
- `summary-blast-radius-too-narrow` (F4): the change description's blast radius leaves out the `circling accept` answer.
