---
round: 2
ledger:
  - key: keeper-hold-command-literal-repeated
    rounds: [1]
    status: resolved
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: pair-message-claims-task-on-old-farm-machine
    rounds: [1]
    status: resolved
  - key: boot-restart-claim-unverified-under-s4u
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: keeper-errors-logged-nowhere
    rounds: [1]
    status: resolved
  - key: old-keeper-stopped-before-task-registered
    rounds: [1]
    status: resolved
---
Round 1 opened five findings on the farm keeper's move to a boot-time scheduled task.
Round 2 reports four of them resolved: the hold command has one declaration, the pair message is conditional on the script's last run, keeper errors go to `keeper.log`, and the task is registered before the old keeper is stopped.

One stays open. The arbiter accepted the boot claim without a Windows run and left one edit to build:
a sentence in `docs/gate-farm.md`, after the line naming `keeper.log`, on what to do when the farm does not answer after a reboot and on the task possibly needing the account's stored password.
The reviewed HEAD did not hold it. The round-2 finding gives the text to add.

No new finding was raised in round 2.
