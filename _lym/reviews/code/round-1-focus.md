---
round: 1
focus:
  - "internal/loomcli/start.go and resume.go: which gates run once before the retry loop (pause coverage, run ownership, the act rule, and in start the seed, driver, status and substrate steps) and are not repeated by a later attempt? Settle whether a change during a wait of minutes (a pause, an adopt, a cancel, a state change) lets the verb spawn or wake a driver it would refuse on a first try."
  - "internal/loomcli: for every state a standing Go-driver wait record can coexist with (running, blocked, other halted states; with or without a live strand or park marker), do both start and resume answer at once, naming the wait and changing nothing? Compare where drivingDriverWait sits in runDriverSpawnAndWait and resumeFromRunState, and what start has already done before it reaches that check."
  - "internal/battenshed/innerrun.go and innerrun_binaryrestep.go: the waiting-driver answer is a success envelope, so childSpawnError returns nil. Settle what batten then records (approval acted on, re-step attempt, drive state) and whether that is right when nothing changed."
  - "The amended entry asks for the no-wait option on batten's child start and on every resume batten runs. Enumerate every path in internal/battencli, internal/battenshed and the dobby that runs loom start or loom resume, as a subprocess or in process, and settle whether any can still block on the wait."
  - "internal/loomcli/parkwait.go and the resume loop: check the wait's bound and each exit (cap expiry, cancelled context, lock re-acquire failure, bootstrap lock released exactly once), what each repeated attempt redoes as a side effect (pusher start, merge probe, retiring-strand removal, directory creation), and whether every driver_not_parked site the entry names is waited on in both verbs, including a run lock held over a non-running run in start."
  - "Test coverage of added behavior: is there a test that fails if batten's child start drops --no-wait, if the start command stops passing its --no-wait flag or wired park-wait seams to spawnOrAwaitPark, or if newLoomCLI leaves parkWait unset? Also check internal/loomcli/parkwait_test.go's tier and tests for duplication against existing refusal tests."
  - "The trimmed Long help of start and resume, internal/loomcli/doc.go, docs/overview.md and _lym/landing/summary.md: does any statement a caller relies on get dropped without a reason, or any claim differ from the code (wake cadence, which conditions are waited on per verb, what a waiting-driver answer changes)?"
---

Seeded from the amended board entry, its source decision D5 and the diff over the review range.
No finding is judged here.
