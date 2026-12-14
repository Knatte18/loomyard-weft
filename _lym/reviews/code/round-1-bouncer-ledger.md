---
round: 1
ledger:
    - key: cadence-immediate-meaning-change-without-reinterpretation
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: every-run-note-waits-under-immediate
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: reported-intake-note-wait-cause-unfound
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unreadable-intake-record-halts-triage
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: orch-triage-role-file-contradicts-wait
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-called-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: filedbyrun-set-for-non-run-filers
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: beam-dobby-intake-notes-not-sent-at-conclusion
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: batchmin-doc-and-readme-describe-old-wait
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round: nine findings, all open.

The gating ones are the missing config reinterpretation for `beam.triage_cadence` immediate, the unfound cause of the 40-minute wait on an intake note, and triage stopping in every dobby when the intake record cannot be read.

The breadth of the hold under `immediate` (every run's notes, or burst filers alone) is a choice the review defers to the run's parent.
