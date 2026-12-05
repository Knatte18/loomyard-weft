---
round: 1
ledger:
  - key: reaching-slack-pane-only-covers-every-line
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised F1: the Reaching Slack pane-only rule in `role-autonomy.md` covers every non-action line, which conflicts with `role-slack.md`'s `[operator]` rule for replies to the operator.
The fix narrows the rule to status lines.
