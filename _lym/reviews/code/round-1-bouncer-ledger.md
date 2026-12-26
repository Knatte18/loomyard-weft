---
round: 1
ledger:
    - key: reached-goal-does-not-end-work
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: no-final-report-prompt-at-limit
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: evaluation-filed-while-parked-task-runs
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: run-between-filing-and-start-unevaluated
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: not-tried-check-stalls-project
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unmarked-evaluator-note-accepted
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: every-machine-files-evaluation
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: verify-skill-rule-misses-task-makers
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: evaluation-source-change-unguarded
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: not-tried-to-passed-counts-as-progress
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: parked-goal-project-reads-due
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: can-wait-sketch-blocks-evaluation
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: replaced-answers-not-told
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: recurring-can-wait-note-files-tasks
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: evaluation-filing-needs-research-label
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: goal-need-dropped-silently
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: texts-speak-only-of-raising-limit
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: notice-drain-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: goal-help-and-refusal-list-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, with 19 findings, all open.
The main gap is that a reached goal has no effect on how the project runs.
The other gating findings are about when an evaluation is due, what the answer call accepts, and who is told when work stops.
