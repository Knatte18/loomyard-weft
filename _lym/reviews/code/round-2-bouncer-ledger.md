---
round: 2
ledger:
  - key: darn-spec-test-pins-stencil-prose
    rounds: [1]
    status: resolved
  - key: report-passage-assumes-index-exists
    rounds: [1]
    status: resolved
  - key: hub-rules-still-name-docs-for-explorations
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-should-be-one-way
    rounds: [1]
    status: resolved
  - key: stale-docs-bench-comments
    rounds: [1]
    status: resolved
  - key: readme-same-outcome-rule-too-strict
    rounds: [1]
    status: resolved
  - key: outcome-unknown-passes-check
    rounds: [1]
    status: resolved
  - key: successor-link-accepts-directory-or-self
    rounds: [1]
    status: resolved
  - key: index-entry-shapes-skipped-silently
    rounds: [1]
    status: resolved
  - key: by-field-names-agent-without-model
    rounds: [1]
    status: resolved
  - key: extra-field-row-pins-yaml-error-text
    rounds: [1]
    status: resolved
  - key: pattern-background-unknown-vs-extra
    rounds: [1]
    status: resolved
---
Round 2 resolved every round-1 finding except one.
F3 carried as F13 (`hub-rules-still-name-docs-for-explorations`): the hub's board label and orch rule live in hub-wide config outside a task session's write surface, so the parent or operator applies the edit or accepts the gap.
It is class `decision`, so it does not gate.
