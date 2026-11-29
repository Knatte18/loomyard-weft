---
round: 1
ledger:
    - key: park-wait-gates-checked-once
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: start-no-run-lock-wait
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: park-wait-wiring-and-batten-no-wait-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: park-wait-cancel-and-unreadable-record-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: start-driving-answer-claims-nothing-changed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: commit-message-claims-start-run-lock-wait
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The main defect is that `lym loom start` and `lym loom resume` check their gates before the park wait and not on later attempts.
The scope gap is that `start` does not wait for a run lock held over a halted run, which the change description records as a design decision.
The commit-message finding depends on that gap and is settled with it.
The rest are missing test rows and a false closing clause in `start`'s answer to a waiting Go driver.
