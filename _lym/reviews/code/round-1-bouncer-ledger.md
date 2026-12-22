---
round: 1
ledger:
  - key: hardener-describe-open-scope-refusal-precedes-row-check
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: ways-forward-to-decision-rule-refused-at-describe
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1, the first: two findings, none gating.

- `hardener-describe-open-scope-refusal-precedes-row-check` (F1): on the hardener recipe the open-scope refusal in `decisionRuleVerb` comes before the Describe row check, so the caller is sent to `decision add` and `--no-change` has no way through.
- `ways-forward-to-decision-rule-refused-at-describe` (F2): the closed-scope refusal of `decision add`/`replace` and the late `parent-review answer` text still point at a bare `decision rule`, which refuses at Describe.
