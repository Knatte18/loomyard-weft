---
round: 1
ledger:
  - key: lym-hub-only-instructions-for-every-substrate
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: seed-test-pins-static-stencil-prose
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: null-substrate-reaches-seed-panic
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overview-describes-lym-only-hardener
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: empty-harness-refusal-routes-hub-wide
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: envkit-hardener-fixture-lacks-substrate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: check-campaign-rows-pin-one-branch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: seed-brief-harness-row-repeats-seed-subtest
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opens every key.
The main gap is that the move to a repository-chosen substrate is incomplete: instructions and docs still assume a lym hub.
The rest concerns the null-value path in config loading, the refusal's routing, and test economy.
