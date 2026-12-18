---
round: 1
focus:
  - "internal/dobbyengine/triageagent.go and loop.go: does the new delivery check fire only when the triage line starts on an already-live strand, and does it restart the strand only when the agent is idle and the line directory is still empty? Settle false-restart cases such as a slow but working agent, and a check that never ends or runs twice."
  - "internal/dobbyengine/triageagent_test.go: do the new tests cover the idle-and-undelivered restart, the delivered case with no restart, and the fresh-strand case? Do they still check what their names say?"
  - "internal/beamcli/dobbyagents.go and internal/shuttleengine/startprompt.go: are the new hooks or helpers wired the same way as the existing agent paths, with errors handled and no leftover state? Does the shuttleengine addition belong in this change?"
  - "doc.go changes in beamcli and shuttleengine: do the added lines match what the code now does, and do they follow the repository's comment conventions?"
  - "Scope against the decision record: the record's Seen and Idea sections are the only answer key, because Scope, Decisions and Acceptance criteria are empty. Does the diff do more than the Idea asks, such as changes to untouched triage paths?"
---

Seed focus for round 1, drawn from the diff stat and the decision record's Idea section.
