---
round: 1
ledger:
    - key: tier0-rows-hand-written-tmux-answers
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: loosened-unreadable-state-checks
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: autonomy-write-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: autonomy-compose-lines-no-literal-rows
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: before-side-commit-departs-from-decision
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: measurements-missing-check-run-and-rerun
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: failed-cd-still-runs-autonomy-step
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: local-override-makes-reported-level-wrong
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: quick-clicks-lose-a-step
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: bar-job-warns-every-redraw
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: design-wrong
    - key: overview-misses-autonomy-verbs-and-toggle
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: orchdiroption-doc-names-only-slack
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: tmuxrec-recordings-predate-autonomy-toggle
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: budget-rows-outcome-not-stated
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-less-than-diff
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: slack-wording-in-shared-toggle-code
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised sixteen findings, mapped one to one to the keys above (F1 to F16 in order).
The gating ones are F1 (BLOCKING, design) and F3 (MEDIUM, design).
F1 is a design-wrong fix: it adds pure functions or recordings and needs a fresh review.
F5 is the run parent's call, not the fixer's.
The remaining findings are local corrections whose text fixes the result.
