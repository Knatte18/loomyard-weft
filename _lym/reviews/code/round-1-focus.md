---
round: 1
focus:
  - "Answer key: read D2, D3 and D7 and their acceptance bullets with the command under '## Source of D3, D5 and D7' in the decision record (hub is /home/knatte/Code/loomyard-LYMHUB). The board entry limits the task to D3 whole and D7's recording steps. Which clause of those, or of the entry's Delivers and Exports paragraphs, does the diff not make or make differently?"
  - "internal/sheddriver/stopidentity.go classOf, with drive.go settleStop: trace which class a stop gets for each decideDrive action, a re-step among them. Does every lym retry that D3 counts reach CountAtRow with a class, both in the halt count and in lym's settles, while only the waits and interrupted re-steps D3 excludes stay uncounted? Check against records the driver itself writes, not hand-built ones."
  - "Identity lifecycle: follow every path that steps the run (the main loop, resumeOpenAttempt, arbiter and tackler resumes, in-rule re-steps, hand-over) and check that the open stop is closed before each step. Can two successive stops with an equal StopKey, within one driver or across a restart, share an identity?"
  - "openFoundStop and ensureTracked classify with an empty driveDecision and driveFacts. For each kind of stop a restarted or failing driver can meet (review or budget escalation, wait by design, network failure, pause, landing, failed state), is the class, the history index and the resulting count the one D3 asks for, including a takeover that overwrites a recorded class?"
  - "haltEntryIndex and CountAtRow: can a blocked or awaiting stop have a last history entry that belongs to another row or an earlier verdict, or a folded entry? Check that each stop counts exactly once, neither twice (entry plus identity) nor zero times, including the synthetic record recordHalt appends and handed-on Awaiting entries."
  - "drive.go handBack and recordHalt: for every route into a hand-back (handBackAs, handOver, handBackFailure, direct handBack calls, done with friction failed), are the four facts recorded and stamped as D7 asks, with the verdict read from the table? Are the facts on the status entry and stop record included in the records commit and not overwritten by a later status write?"
  - "Wiring in internal/loomcli and internal/battencli: do the autonomy level source and its argument, the status paths, the stop record lock and the commit pathspecs match between the two drivers and the other users of those helpers? Does BudgetEscalation read the pending escalation correctly where batten or a nil seam is involved?"
  - "Tests against the D3 and D7 acceptance bullets within this task's scope: is each listed case pinned through the driver's real records with independently derived expected values?"
  - "_lym/landing/summary.md: check its claims against the diff, and check the Merge danger door and blast radius against every package and persisted record format the diff changes."
---

Seed focus for round 1.
The diff adds a persisted record and new fields on two existing record formats, and the count depends on how the driver classifies and tracks stops across paths.
