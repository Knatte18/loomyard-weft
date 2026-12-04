---
round: 1
ledger:
    - key: orch-full-autonomy-release-skips-no-parked-entry
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: front-task-escapes-parked-project
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: replay-parked-field-row-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: summary-overstates-release-refusal-reach
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: board-skill-omits-park
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: dobbytasks-park-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1, first review of the range.
F1 is the orch contract's missing parked skip under full auto.
F2 is a front-task exemption that needs the parent's ruling.
F3 and F6 are missing pins for the replay's parked row and `DobbyTasks`'s `Parked` wiring.
F4 and F5 are prose corrections to the change description and the board skill.
