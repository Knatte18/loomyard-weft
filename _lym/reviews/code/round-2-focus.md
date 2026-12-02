---
round: 2
focus:
  - "internal/shuttleengine/run.go Runner.Send and the verified send path (sendVerified, sendContext): settle whether any line can be typed into the writer's pane after a gate entry's hold file is written, including a send that passed its hold check before the hold existed."
  - "internal/shuttleengine Gate closures that call newSendContext: settle whether any closure sends to the writer through the verified path while its own gate hold stands, and whether the run's own re-prompt and pending sends go out only after the hold ends."
  - "internal/loomcli/circling.go settlerRefusal and the arbiter-hold deadline: settle whether a test reaches the comparison that frees the stop at the marker's deadline, and whether a geometry read error is reported as a read failure rather than as the arbiter holding the stop."
---

The focus names where to look and which question to settle; each entry stands alone.
