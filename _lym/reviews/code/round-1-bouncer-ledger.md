---
round: 1
ledger:
    - key: budget-halt-lacks-counts
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: wayforward-names-refused-verb
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: unjudged-halt-contradictory-resume
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: halt-drops-full-log-path
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-work-skip-spawns-fixer-on-terminal
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: kept-round-report-skipped-gate
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: late-cancel-hides-terminal-halt
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: recipe-comments-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, first ledger. Eight findings, all open. The two BLOCKING ones are the cost-baseline halt missing its counts and the ways forward that still name a verb a batten run refuses. The halt text also has defects: contradictory resume effects, a dropped log path, and a kept round whose fixer report may never have passed its gate. A no-work skip path spawns a fixer on a terminal stop. A late cancellation hides the halt. The recipe comments are stale.
