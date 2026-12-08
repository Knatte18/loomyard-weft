---
round: 1
ledger:
  - key: renamed-test-judged-by-source-name
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: partial-class-parts-judged-alone
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unseen-base-class-ignored
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: category-sources-read-as-none
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: open-class-name-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: call-filter-precedence-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: preprocessor-branches-both-counted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: running-tier-terms-trimmed
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: shared-type-rule-order-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dotnet-hub-doc-omits-call-filter
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
Most findings concern `internal/dotnetimpact` reading a definite "no match" where the source does not settle the answer, which drops a test class the runner would select.
The rest are missing test pins in the .NET gate flow, the trimming of a running tier's class terms, and one doc line.
