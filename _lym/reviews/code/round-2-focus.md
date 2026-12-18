---
round: 2
focus:
  - "internal/relayengine/takeover.go#takeOver and readTakenOverMailbox: settle whether the AUTONOMY mailbox of the old module is read exactly once at the first tick after takeover in every case, including when the old .lym/autonomy/relay.json is absent, and that a later tick does not read it again."
  - "internal/relayengine/held.go#holdOperatorHalt and usernote.go#payNote: settle whether an operator-step halt whose run status cannot be read at the first notice still files exactly one user note on a later tick, and never files a second."
  - "PATTERN.md, the PATTERN-code-conventions, PATTERN-fabric-core, PATTERN-run-fsm and PATTERN-hub-events entries, and each one's pattern/ background opening rule line: settle whether any entry the task's declared PATTERN changes do not list differs from its text at the base commit 63427a5e6cd792a5cbdfe56ee24575191d9d14f6, and whether PATTERN-autonomy-module and PATTERN-run-relay carry exactly their declared text."
  - "Tests under internal/dobbyengine and internal/relayengine for the operator-step halt at full: settle whether one tier1 flow checks, together, the hold, the whole way-forward commands in the knock-off and user note, the silence of nudge, piecer start and chase, and no second note on a second relay tick."
  - "internal/relayengine/takeover.go#sendEscalatedHolds and the forwards merge: settle what a failure partway through a takeover leaves behind, namely whether lines are re-posted on the next tick, whether a missing orch strand blocks the forwards, answerers and waits from being taken over, and whether a taken-over forward file can be pruned by the module while its relay entry stands."
---

Focus is limited to the areas where round 1 found defects, so the next reviewer checks the changed code there with fresh eyes.
