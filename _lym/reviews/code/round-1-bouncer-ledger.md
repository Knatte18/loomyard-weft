---
round: 1
ledger:
  - key: realgithub-verdict-check-repeats-production-formula
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
---

Round 1 is the first round and has no earlier ledger.
F1 maps to `realgithub-verdict-check-repeats-production-formula`: the `TrustVerdicts` subtest derives its expected value with a helper that repeats the production rule.
It is non-gating, and the tier0 rows already pin the rule with literal expectations.
