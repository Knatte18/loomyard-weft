---
round: 1
ledger:
    - key: first-landed-run-not-tented
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: step3-gate-refused-is-red
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tented-start-faults-omitted
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: idle-probe-wrong-cause
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: steps-4-to-7-not-run-no-ruling
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: step6-in-tent-exchange-omitted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: setup-task-count-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: step8-no-verdict-no-mail-note
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: step2-evidence-unnamed
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: writer-slips-not-recorded
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
---
Round 1 is the first review of the lyt tenter trial report. The ledger has ten open keys, one for each of F1 to F10.

- **Gating:** the report calls step 3 green and calls the first landing tented. The records show an unconfined landing and a refused gate run (F1, F2). The idle probe's cause is also wrong (F4).
- **Scope:** the report leaves out tented start faults, the step 8 verdict, the evidence for step 2 and the writer's two slips (F3, F8, F9, F10).
- **Decision:** the steps 4 to 7 ruling is the parent's to make (F5).
- **Consistency:** the Setup task count is stale (F7).
- **Design:** step 6 leaves out an in-tent exchange that worked (F6).
