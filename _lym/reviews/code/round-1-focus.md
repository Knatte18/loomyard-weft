---
round: 1
focus:
  - "battencli.HubSlots against the dobby's own runsInFlight and slotsTaken: do both count the same runs in every run state, including first passes that left no status file yet and runs of cancelled, parked or removed worktrees?"
  - "The overshoot bound stated in internal/dobbyengine/doc.go and the change description: does it hold across several dobbies and ticks, given one hub read per tick, several starts per tick and the time before a first pass becomes visible to another dobby?"
  - "Failure paths of HubSlots in startReady and DobbyViewReader.Read: what does an unreadable or invalid prime beam.yaml, board, owners record, machine identity or another pair's anchor marker stop, and is the rest of the tick and the status output still served?"
  - "Does every dobby resolve beam.hub_max_runs from the same layers (prime, hub, machine), including HubSlots, the board README's readHubSettings and a beam's own write to the key, and does each write path that changes the value refresh the board files?"
  - "BuildView and the status lines against the start step: do at_hub_max_runs and at_max_runs agree with what startReady would do with front tasks, held tasks, backoffs, pending first passes and both caps at once?"
  - "The amended board entry against the diff: is the cap checked before every start path a dobby has, and does the README Settings presentation show the hub cap as the entry asks?"
  - "Coverage of behaviour the diff adds: status header and wait reason, lazy once-per-tick read, resume log line, pawl run without its hold, and the refresh on a write to the key."
  - "Documentation and help text that enumerate what holds a start or what beam.max_runs bounds: does any place the diff leaves unchanged now read wrong?"
  - "Merge danger in the change description: check the two-way door and the one-word blast radius against the new default's effect on an existing hub and against every surface the diff can break."
---

Seed for round 1.
The decision record holds only the `## Goal` board entry, with no `Added after Discussion` entries, so that entry alone is the measuring stick.
