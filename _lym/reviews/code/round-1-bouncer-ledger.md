---
round: 1
ledger:
  - key: reinterpretation-outside-contract
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: scope-own-stderr-line-on-whole-run
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rewrite-test-misses-kept-values
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: own-case-untested-with-card
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-reinterpretation-registration-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: copies-refusal-omits-own
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dotnet-guide-scope-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: derive-error-misnames-set
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: targets-doc-names-only-impacted-set
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings, F1 to F9, in that order of the keys above.
Only F1 reaches MEDIUM, and it is a `decision` finding about widening the reinterpretation contract or flagging instead.
The rest are LOW or NIT corrections of tests, messages and docs.
