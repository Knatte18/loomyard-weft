---
round: 1
focus:
  - "internal/hubevents/importance.go: does the importance mark, derived from kind, class and actor, keep every event the D8 added entries name (knock-offs, each arbiter, tackler, piecer and orch call, landings, releases, holds, operator decisions) and leave out chases, progress lines, routine replies and config noise? Check each against the kind, class and actor its writer in the tree records."
  - "internal/hubevents/digestfile.go, record.go and replayer.go: is digest.md rendered on every append and on replay, committed with the record, and claimed in a merge without leaving a stray or conflicting change? Check the failure paths against PATTERN-hub-events (a failed write never fails its caller), and check how lines from an older binary or with absent optional fields are read."
  - "digest.md content: does it hold the last 24 hours rolling, newest first, grouped by entry, each event with actor and why? Judge the window anchor at the record's newest event, and the render path chosen, against the added entry that asks for the path README.md is rendered by."
  - "internal/reportengine/orchsettles.go and runs.go: per stop class, are the orch-settled stops, the count over beam.halt_chase_min and the median computed from the stop-to-settle timing correctly? Settle which worktree D8 says the threshold is read in against where the code reads it, and what happens to unstamped, repeated or unsettled hand-backs and to moving the settle-record read into run selection."
  - "internal/reportengine/digest.go, internal/reportcli and dobbyengine/reportflush.go: are wake, batched and flushed counts per class taken from the class and delivery fields over the span, is each lym-settle actor shown, does the important-only flag filter what it says, and do the ids a flush event writes read back exactly, including empty, large or oddly formed ids?"
  - "internal/dobbyengine/triage.go and beamcli/dobbytriage.go: at full, is a flagged note left out of every triage path and are enhancement and feature notes taken; is the level decided only through stopclass (PATTERN-autonomy-table); is behaviour at other levels unchanged?"
  - "internal/boardengine and boardcli: is triage_skip settable, clearable, trimmed, dropped on a type change, merged on replay and shown, across every write and read path of a board entry, and what does a binary without the field do to it?"
  - "Docs, glossaries and stencils: do the constraint docs and any role wording about assessing notes at full or reading the digest match the change, and do the claims in _lym/landing/summary.md, including its Merge danger calls, hold against the diff?"
  - "Tests and commit trailers: check the Loosened-Check trailer on the batten span test for a measured cause and an unweakened check, the changed off-type note in intake_test.go, and the ratchet entry in cmd/lym/filelength_test.go."
---

The range spans the event record, the board format, reports and triage.
The entries follow the D8 and D10 parts of the board entry and their added entries.
