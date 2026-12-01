---
round: 1
ledger:
  - key: card-gate-covered-tier-guard-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: implementer-stencil-guard-rule-batch-only
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pattern-test-speed-unrequested-placement-rule
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings.
F1 maps to `card-gate-covered-tier-guard-untested`: the card gate's guard tiers include tiers a kept tier covers, and no test row exercises that.
F2 maps to `implementer-stencil-guard-rule-batch-only`: the batch gate section's guard-test fix rule still speaks only of the batch gate.
F3 maps to `pattern-test-speed-unrequested-placement-rule`: a general scan-placement bullet the board entry did not ask for.
