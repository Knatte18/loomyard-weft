---
round: 1
ledger:
  - key: root-drive-self-ends-in-target-orch-pane
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: root-drive-identity-ensured-after-stop
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orch-stop-help-omits-no-session-case
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: root-drive-test-runs-no-start
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: summary-omits-orch-bring-down-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed the new `lym beam root-drive <slug>` verb; the review found no blocker.

- `root-drive-self-ends-in-target-orch-pane` (F1, gating): `BeamDown` kills the caller's own pane, so the dobby end, the owner write and the report never happen. The proposed fix adds a refusal and an exported orchcli function, so it needs a fresh review.
- `root-drive-identity-ensured-after-stop` (F2): an unresolved config directory is refused only after the beam is down.
- `orch-stop-help-omits-no-session-case` (F3): the `lym orch stop` Long text lags `stopOrch`.
- `root-drive-test-runs-no-start` (F4): the integration test asserts the inputs of the start rule and runs no start. The review could not confirm that a tier-1 test can run one.
- `summary-omits-orch-bring-down-change` (F5): the change description omits the behaviour change for `lym beam stop` and `lym orch stop`.
