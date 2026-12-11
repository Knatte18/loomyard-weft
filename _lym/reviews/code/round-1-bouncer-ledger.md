---
round: 1
ledger:
    - key: research-study-outcome-stale
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: descendant-inherit-gate-test-missing
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: slot-hold-bound-omits-build-rerun
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: drift-acquireslot-doc-old-inherit-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: placementfacts-inheritedslot-doc-old-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings, all open.

- The gate bug-hunt study's preamble outcome and index entry were not updated for the five faults the diff fixes.
- No gate-level test is left in which a nested gate call that descends from the slot holder runs in the held slot.
- Three doc texts lag the code: the slot hold bound leaves out the crashed build's rerun, and two comments still state the old inheritance rule.

The review rejected three candidate points: self-pid inheritance as unlicensed scope, the `KillTree` bound for an exited reused-id leader, and a normally ended line's background child surviving a later supersede.
