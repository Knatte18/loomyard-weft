---
round: 1
ledger:
    - key: board-read-triggers-miss-orch
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: same-pass-tasks-not-chained
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: project-release-handled-two-ways
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: research-release-skips-run-cap
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: notes-filed-before-full-treated-two-ways
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: note-behind-waiting-note-released
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: orch-role-says-operator-releases-fix-notes
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round.
The open findings concern the full-autonomy release rules for board notes and draft tasks:
when the orch reads the board, how tasks are chained, how projects, research notes, held bug notes and waiting notes are treated,
and one line of the orch role that disagrees with the new rule.
The notes-filed-before-full item offers a choice that belongs to the run's parent.
