---
round: 1
focus:
  - "internal/loomcli/landingdeps.go pushRidingOutBusyLock and the new pushlockwait.go: settle whether the record's write, start time and removal hold on every exit and on a killed or resumed step, and whether each task-branch push that can ride out a busy push lock goes through this path."
  - "Other readers of wait records: find every consumer that treats a live parent lock wait as a wait or as activity (such as the agent-activity reading that TestAgentActivity_LiveLockWaitReadsAsActivity covers), and settle whether each must also see the push lock wait."
  - "internal/loomcli/reviewstatus.go reviewWaitingFor: settle whether the new link keeps the documented wait order, including behind a gate wait, and matches contracts/specs/loom-status-spec.md; check whether any other doc lists the waits or the loom scratch records and now disagrees."
  - "internal/loomcli/checklist.go driveWait handling: against how sheddriver writes, clears and reads the DriveWait record, settle in which run states the wait can stand and whether the line is right in each, including a stale record, a paused or awaiting run, and a gone driver."
  - "Test coverage of the added behaviour through the public surface: the checklist poll reading the DriveWait record (standing, driver gone, unreadable) and reviewWaitingFor reaching the push lock record."
  - "_lym/landing/summary.md: check its claims against the code, including the retry durations, which waits already write records, why status omits the network wait, and the Merge danger door and blast radius."
---

The settled scope is the single `Added after Discussion` entry of the decision record.
It asks for a push lock wait shown by both `lym loom status` and the checklist, and a checklist line for the driver's network re-step wait.
GitHub merge retries are out unless they fit the same record with no new mechanism.
