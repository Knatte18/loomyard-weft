---
round: 1
ledger:
    - key: card-none-tier-empty-on-foreign-symbol
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: card-symbol-target-misses-input-paths
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: extensionless-file-seeded-as-symbol
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: covers-drops-tier-of-other-tested-language
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: landing-narrowing-skips-other-languages
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: every-row-test-misses-own-language-case
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: loosened-checks-without-trailer
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: language-table-rule-omits-extras-read
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: card-form-go-tier-exception-undocumented
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: go-scoper-refusal-texts-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: docs-tie-go-extras-to-hub-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: missing-root-cause-trailer
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so nothing is carried forward.

The open design findings cluster in two places. The `--card` form leaves tiers out in three cases: a `none` tier on a foreign symbol, a declared input named only by a symbol, and an extensionless file. `covers` compares the scoper's row where it should compare the language whose tests run. The test over every row has one unasserted case.

The landing-narrowing question is a choice for the operator or the run's parent: accept the opt-in narrowing at landing and record it, or keep landing as it was.
