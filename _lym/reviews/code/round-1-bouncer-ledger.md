---
round: 1
ledger:
  - key: one-test-call-can-run-no-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: accepted-one-test-call-runs-many
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: card-fixer-told-refused-calls
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gate-carry-rule-stale-on-billed-tier
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: board-word-split-false-warning
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: printed-ways-forward-are-refused
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: separate-option-value-refused-unexplained
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: non-unique-target-accepted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: copies-refusal-names-old-limit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: run-call-rule-omits-tier3-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: plan-spec-tier3-always-billed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round. The review finds that the diff builds what the board entry asks for, on a hub that sets `gate.tiers.tier3.billed` to false.

The open design problems are in the one-test call itself. The rendered call can run no test on an empty diff, and the one-test check admits calls that run many tests (nextest filtersets, a tier command's own selection, a pytest command without `{targets}`).

The other findings are texts and printed ways forward that still describe the old rule for tier 3, a board warning that splits quoted values, and narrow gaps in what the check accepts or explains.
