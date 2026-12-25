---
round: 1
ledger:
    - key: research-study-status-stale
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: run-limits-rule-omits-root-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: batch-and-merge-help-omit-chosen-project
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: hubshortname-doc-omits-default-project
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (F1 to F4, in ledger order). The review found that the code does what the board entry asks, and reported a passing gate on `internal/boardengine` and `internal/boardcli`.

The one gating item is the goal-driven research study: the diff builds one of its gaps, while its preamble and index entry still say nothing has acted on it.
The other three are text gaps: the agents' rule states no case where the note stays in the root, two help texts leave the chosen project out of the notice, and one config doc names only half of what the shortname decides.
