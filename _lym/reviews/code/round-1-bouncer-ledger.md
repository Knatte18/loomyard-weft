---
round: 1
ledger:
  - key: config-option-spelling-hides-unresolved-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: split-config-option-value-carries-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: stencil-fork-rule-omits-unresolved-keys
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-names-missing-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: split-dash-c-directory-carries-global-config
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: package-doc-narrower-than-unresolved-rule
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened six findings (F1 to F6, in the order of the entries above).

Three of them concern the same audit in `internal/burlerengine/cluster.go`: the position of an unresolved word can be misread, through an option spelling the walk does not know (F1) or through an unquoted value the shell splits (F2 for `git config` option values, F5 for `-C`).
If later rounds keep finding further instances, that is a question about the method and not about one more missing case.

F2's fix changes which calls count and alters what an existing test row pins, so it needs a fresh review.
