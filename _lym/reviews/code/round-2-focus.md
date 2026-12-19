---
round: 2
focus:
  - "Does the record that tells a live llm driver strand from a dead one meet what the board entry asks, or does a ruling in the decision record accept what it shows? Look at writeBeat and its callers runUntilStop and waitLoopEnvelope (internal/shedverbs/loopwait.go), and its readers childDriving (internal/battencli/dobbyreads.go) and strandSeenSinceNone (internal/battenshed/innerrun_haltquiet.go). Cover a driver handling a stop with no waiter running, and a late strand that dies before it runs a waiter."
  - "Do the comments on the beat claim only what it shows, including which process runs the waiter for a brokered loom-step (internal/loomcli/brokerrun.go runBrokeredLoomStep)? Look at internal/dobbyengine/passes.go (RunView.ChildDriving), internal/battencli/dobbyreads.go (childDriving), internal/shedverbs/doc.go, internal/shedrun/paths.go (DriverBeat), internal/battenshed/innerrun_haltquiet.go (DriverBeatLive) and internal/battenshed/doc.go."
  - "How does DriverBeatLive (internal/battenshed/innerrun_haltquiet.go) treat a beat dated after now, for example after a wall-clock step back?"
---
