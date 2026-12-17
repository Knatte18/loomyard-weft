---
round: 1
ledger:
    - key: keeper-hold-command-literal-repeated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: pair-message-claims-task-on-old-farm-machine
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: boot-restart-claim-unverified-under-s4u
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: keeper-errors-logged-nowhere
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: old-keeper-stopped-before-task-registered
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opened five findings on the farm keeper's move to a boot-time scheduled task.

- The keeper's hold command is written both in the keeper and in step 7's stop filter.
- The pair message tells an operator of a machine set up by the earlier script that the task exists, and no longer says to rerun the script.
- The claim that the farm returns after a reboot with no one logged on has no run on Windows behind it. This one is for the run's parent to decide.
- Keeper errors go to a host nobody reads, and the change description says they are logged.
- Step 7 stops the old keeper before the new task is registered, so a failed registration leaves no keeper.
