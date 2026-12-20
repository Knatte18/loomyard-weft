---
round: 1
focus:
  - "internal/shuttleengine/activity.go ReadStrandHookActivity with claudeengine/settings.go and codexengine/command.go: list every writer of the events file and the activity stamp on each engine (SessionStart, SessionEnd, Notification, StopFailure, the creel Stop command and idle waiter included) and settle whether each write is evidence of a live driver. Check in particular a write made as a driver session is ended or removed, against both DriverLive and strandSeenSinceNone, and whether the doc comment, commit message and summary claims about when the hooks write hold on every engine."
  - "internal/battencli/dobbyreads.go childDriverRecords: settle whether the llm driver's run directory, untented and tented, actually lies under the run-dir root this resolves from pair's shuttle config and pair.AnchorPath(), with a run.json whose strandName loomengine.IsDriverStrand accepts. Settle also how the orphan sweep in shuttleengine/rundir.go treats a driver's run directory in the two cases the record names."
  - "The two cases in the decision record's Goal (a driver handling a yield or error stop with state running, past DriverBeatStale; a strand that comes up in a halt and dies before its first waiter): trace each end to end through childDriving and HaltQuiet and settle whether it is closed, including the gaps between hook writes during a long turn or a long tool call."
  - "The new Session reading adds a shuttle config load and a run-directory scan to childDriving and childHaltQuiet: settle what a failure of it does to the dobby's pass compared with before, and when it runs relative to the cheaper checks."
  - "Test coverage of the wiring: settle whether any test fails if childDriverRecords resolves the wrong anchor or predicate, or if DriverLive ignores the session record."
  - "Prose outside the diff that still says the driver beat alone decides liveness, for example internal/dobbyengine/passes.go, internal/dobbyengine/doc.go and internal/battencli/dobbyreadrules.go (the beatLive fact): settle whether each still agrees with the changed behaviour."
---

Seeded from the decision record and a first look at the diff `ed6a7eca485e8c9cf977c3293cd2e99dd61237c7..HEAD` (one commit). The record has no plan, decisions or rulings, so its Goal is the answer key.
