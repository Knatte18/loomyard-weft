---
round: 1
ledger:
    - key: darn-spec-test-pins-stencil-prose
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: report-passage-assumes-index-exists
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: hub-rules-still-name-docs-for-explorations
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: merge-danger-door-should-be-one-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: stale-docs-bench-comments
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: readme-same-outcome-rule-too-strict
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: outcome-unknown-passes-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: successor-link-accepts-directory-or-self
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: index-entry-shapes-skipped-silently
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: by-field-names-agent-without-model
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: extra-field-row-pins-yaml-error-text
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pattern-background-unknown-vs-extra
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round; no earlier ledger exists.
The gating findings are `darn-spec-test-pins-stencil-prose` (BLOCKING) and `report-passage-assumes-index-exists` (design, MEDIUM).
`hub-rules-still-name-docs-for-explorations` needs a parent or operator edit to hub-wide config and is not gating by class.
The remaining keys are local corrections whose text the review fixes.
