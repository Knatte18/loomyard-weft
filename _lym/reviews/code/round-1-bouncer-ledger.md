---
round: 1
ledger:
  - key: replay-merges-approval-over-unseen-goal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: goal-section-cut-at-fenced-heading-line
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: last-run-retry-refused-by-own-count
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: done-project-lifts-reached-budget
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: nested-goal-escapes-outer-budget
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: triage-prompt-forbids-feature-release
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: changed-check-not-recorded-in-project-record
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: same-tick-overrun-told-as-refused-start
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: spec-omits-front-task-budget-exemption
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: dobbyengine-doc-old-release-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-feature-note-triage-contradiction
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beam-status-doc-omits-reached-budget
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: withparked-comment-lost-space
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised 13 findings: 7 MEDIUM, 5 LOW and 1 NIT.
The ordinary case (one project on one machine) works.
The defects are at its edges: replay across machines, goal parsing inside code fences, budget holding and counting (retry of the last run, done projects, nested projects, several starts in one tick), and prompt and doc text that did not follow the new release and budget rules.
Three fixes change a rule or contract and need a fresh look: the replay judgement, the budget of a done project and the counting on every project above a task.
