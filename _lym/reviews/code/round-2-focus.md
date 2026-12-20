---
round: 2
focus:
  - "internal/battenshed/innerrun_haltquiet.go, lastSeen, DriverLive and strandSeenSinceNone: when the waiter's beat alone would decide, can a failing or costly Session reading (shuttle config load, run-root directory read) still change the answer or run? Do the tests in internal/battenshed/innerrun_halted_test.go cover a failing Session reading?"
  - "internal/battencli/dobbyreads.go, childDriverRecords: does every name it uses, the shuttle config module name included, come from its named source as PATTERN-code-conventions asks?"
  - "A loop driver's session records are written by engine hooks (internal/shuttleengine/claudeengine/settings.go buildSettings, internal/shuttleengine/codexengine/command.go hookSettings) and go stale after shedverbs.DriverBeatStale. What does the probe pass in internal/dobbyengine/passes.go do while a driver runs one long tool call, and do the change description's Design decisions and the DriverRecords.Session doc say so accurately?"
  - "Do the prose and names that describe what makes a child read as driving agree with the code: internal/dobbyengine/passes.go RunView.ChildDriving, internal/dobbyengine/doc.go, driveFacts in internal/battencli/dobbyreadrules.go, internal/battenshed/doc.go, the DriverRecords.Session doc, internal/shuttleengine/activity.go and _lym/landing/summary.md? Check each claim about when hooks write against what each engine installs."
---
