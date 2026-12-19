---
round: 1
focus:
  - "In-process loop lifecycle (internal/shedverbs/loopwait.go runLoopInProcess and runUntilStop, internal/loomcli/drivewiring.go): does each thing the detached keeper and loop process provided still hold when the loop runs in the driver? Check signal handling and teardown, the loop lock and pid record, a panic or os.Exit inside stepping or a child goroutine, the discarded envelope writer and how the waiter then reads the outcome, the driver's role registration, and resume, hand-over and park paths."
  - "Waiter beat during an in-process loop: who reads the beat, the driver lock and the loop lock, and do they still read a long step, a settling driver or a dead driver correctly now that waiter and loop are one process?"
  - "Process fold coverage against the record's Scope item 1: enumerate every process that only waits for another in a run (loom drive, the until-stop keeper and waiter, loom checklist, creel hook-wait, batten's driver and dobby) and settle for each whether it is folded, and if not, what the diff or its commit messages say about why."
  - "Load-only-what-each-verb-needs against Scope item 2: is the deferral of hubview's templates and markdown renderer all the change needs, or do other package-level initialisations loaded by waiting verbs remain? Check that no package-level value or init still depends on the old eager parse, and that a broken template still fails some test."
  - "Heap profiling against Scope item 3 and the record's 2026-12-19 ruling: does the start-heap test cover every long-lived process kind, gate kinds included, and are the figures, the per-run total before and after, and the earlier live table stated where the record asks?"
  - "cmd/lym/startheap.go and its test: is the report env var safe in a production binary (inherited by child processes, early exit 0), does the single profiled command justify the by-package attribution and the shared-load claim, and does the heap budget measure the path the change moved?"
  - "Tests against the new in-process path: is it exercised for failure behaviour (panic recovery, signal, adoption of an already running loop, beat), and do the existing drive and until-stop tests in other tiers still test what their names say now that drive sets InProcess?"
---
Seeded from a first read of the diff stat, commit messages and the main code hunks. No verdict is implied on any entry.
