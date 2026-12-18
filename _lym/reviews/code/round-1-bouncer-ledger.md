---
round: 1
ledger:
  - key: run-limits-own-entry-drop-timing
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: plan-spec-unreachable-pointers
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: final-summary-spec-validation-list-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: readonly-allowlist-description-rules
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: rename-mechanic-go-copy-untested
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: duplicated-cwd-to-hub-resolver
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: fragment-comments-enumerate-includers
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: overview-prose-omits-description-rules
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings, all open.
The one gating item is the run-limits fragment, where merging the old copies made the plan writer's wait-for-the-record timing apply to every reader.
The plan spec's pointers to text that was moved into stencils are the other MEDIUM, and do not gate.
The rest are small local corrections.
