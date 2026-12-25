---
round: 1
ledger:
  - key: failed-strand-removal-never-retried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: answerer-missing-from-cutoff-roles
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: driven-beam-describer-not-checked
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: sampler-and-pr-review-sessions-uncovered
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: cutoff-line-claims-no-task
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: one-lock-probe-error-hides-all-starts
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: failed-mark-clear-relaunches-agent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: notice-stencil-lacks-cutoff-case
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-omits-cutoff-step
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: intake-test-header-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 found the core mechanism sound for the reported case: a start holds an OS-freed lock and its record reads pending until the start is done, and the dobby then names and ends the session.
Open are one failure path that loses the retry, a line that can be false, three starts with the same fault left uncovered (answerer, driven-beam describer, Sampler-Session and PR-Review sessions), and smaller error-handling and documentation gaps.
The review was by reading only; no test or gate was run.
