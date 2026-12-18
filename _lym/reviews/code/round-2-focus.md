---
round: 2
focus:
  - "internal/relayengine/stepnote.go runMovedOn and internal/beamcli/dobbyrelay.go pairRunState: settle whether the user note of an untaken operator step can still be closed done when the run halts (Halt Stuck), fails or goes to the same row again, rather than leaving the row."
  - "internal/relayengine/stepnote.go takeUpStep and answerer.go settleAnswerer escalate branch: settle whether a failed record read or failed first write of a step can still lose the step once the question's hand-on is written."
  - "internal/relayengine/usernote.go closeUserNote and stepnote.go settleSteps: settle whether a hub event can say a note was closed when no note stood."
---

Focus targets the code paths where the relay decides a step is taken, and where a write failure can drop an owed note.
