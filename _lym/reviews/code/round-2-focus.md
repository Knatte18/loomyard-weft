---
round: 2
focus:
  - "internal/dobbyengine/piecer.go, sendOwedLine and its callers in piecerStep, settlePiecer and handOnPiecerStop: does a handed-on stop's send-attempt bound span probe ticks, as deliverRunNotice's runNoticeMaxAttempts does, rather than fast scheduling ticks, so a short creel or orch outage cannot drop the stop?"
  - "internal/dobbyengine/piecer_test.go and severe_test.go: does a test fail if piecerStallKinds gains the halt or question kind, so that a halt handed to the orch or an agent's open question could go to a piecer at full autonomy?"
  - "internal/dobbyengine/piecer.go, recordPiecerSettle, settlePiecer, dropPiecer: is the settle event's delivery true to whether the line was sent, and is it written once when the state write that drops the piecer fails?"
  - "internal/dobbyengine/piecer.go, settlePiecer: is a verdict file that is written but does not read treated as final before the piecer's deadline has passed?"
---

Focus entries name where to look; the reviewer still reads the whole range.
