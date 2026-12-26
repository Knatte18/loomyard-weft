---
round: 1
ledger:
  - key: unkeepable-toolchain-downs-whole-farm
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: frame-cap-depends-on-language-order
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: other-language-slow-fetch-ends-farm-attempt
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gate-status-hides-row-refusal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: per-row-test-skips-dependency-choice
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: second-row-gets-first-rows-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: keep-off-help-old-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-doc-python-stays-local
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: admit-comments-say-pairing-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: field-comments-per-hub-language
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the diff routes a run's language, toolchain, dependencies, lease and kept-off check by its tier's row.

The open design items are all places where one language or row still affects another, or where that effect is hidden:
an unkeepable toolchain downs the farm for the whole hub, the frame-cap check depends on language order, a slow fetch for another tier ends the attempt, and `lym gate status` does not show a refused row.

The test over every table row does not reach the choice of a tier's dependencies.
The rest are one refusal-cause case and four stale texts.
