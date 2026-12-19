---
format: 5
approved: true
language: go
---

# Plan: cut the tests of dobbyengine, battencli and battenshed

Cut the test code of `internal/dobbyengine`, `internal/battencli` and `internal/battenshed` the way the fabric engine's tests were cut:
each rule a test reaches only through a whole pass, verb or loop moves into a pure function with a `tier0` table test,
each package gets one shared rig and a few broad flows, and the narrow tests the rows and flows cover are deleted by the redundancy report, one card per package.
Production behaviour does not change.
Each package runs its rule cards first, then its rig and flows, then its cut; the three packages share no test file but `cmd/lym/filelength_test.go`, where cards 13 and 18 each lower their own entry, so their card runs can go side by side.

## Card Index

1 — dobby-chase-rules — knock-off chase move and stall skip as pure functions with one table
2 — dobby-stall-rules — stop-stall list, overrun bound and verdict, medians freshness as pure functions
3 — dobby-start-rules — first-pass outcome, admission, hold episodes, backoff and fast-lane order as pure functions
4 — dobby-cadence-rules — notice, reminder, report-flush cadences and the kept-pair line as pure functions
5 — dobby-intake-triage-rules — intake conclusion and triage agent verdict as pure functions
6 — dobby-lock-wait — `Deps.FreshLockWait` and the pure lock-wait choice
7 — dobby-rig — one `tier0` rig in `rig_test.go` with per-family options
8 — dobby-pass-flows — pass and intake/triage flows; stall chain and relay flows move to `tier0`
9 — dobby-loop-daily-flows — loop flow holding the lock rules with short waits, and the daily-jobs flow
10 — dobby-cut — delete dobbyengine's narrow tests by the redundancy report
11 — batten-beam-catchup-rules — beam land filters and catch-up failure kinds as pure functions
12 — batten-dobby-read-rules — drive, hub-slot, steady-status and listing rules split from their reads
13 — batten-arm-rules — act refusal, pre-drive, continue-pass, pre-step kind and window rules split from their reads
14 — batten-tier0-rig-wiring — `tier0` rig, one wiring test, and the six wired tests it replaces deleted
15 — batten-flowrig-outliers — the flow rig takes the bare-shape copies and the flows' own helpers
16 — batten-flow-cut — battencli's `tier1` flows lose what rows and lower packages cover; deploy is one table
17 — batten-cut — delete battencli's narrow tests by the redundancy report
18 — shed-innerrun-rules — re-step, awaiting, done wait, respawn cap and stop-hold eligibility as pure functions
19 — shed-producer-rules — create and teardown verdicts as pure functions
20 — shed-rig — one `tier0` rig in `rig_test.go`
21 — shed-flows — inner-run, failure and notice flows, and one outcome table per producer
22 — shed-cut — delete battenshed's narrow tests by the redundancy report
23 — research-preamble — the study's preamble outcome and index entry name this cut

## Shared Decisions

### Decision: rules in new files beside their callers

Every pure function a rule card creates is unexported, in its own package, called by the production code it came out of, and lives in a new production file the card names,
so no file on the `cmd/lym/filelength_test.go` ratchet grows (`innerrun.go`, `wire.go` and `arm.go` shrink or stay) and no file passes 1000 lines.
A rule whose input is another module's error or record takes a package-declared kind or value that its call site maps the real input to; the kept flows prove the mapping over the real module.

### Decision: deletion goes by the redundancy report

Per the decision record's added entries, the cards plan the rows, the rigs and the flows, and each package's cut card deletes every test the report of `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-dobby-batten.md` lists as removable whose rule a kept row or flow holds.
The report is not committed; the stderr line `redundancy: <pkg> (<n> tests)` and the report's candidate list are its evidence.
The report judges top-level tests only, so a subtest goes only where a card names it with the row or flow step that holds it.
The cut card's commit message matches each deleted test to its covering row, flow or lower-package test, or to its D6 clause, and the report run after the cut is the proof that no deleted test was the only holder of a rule.
The tests named in cards 9, 14 and 16 go there because those cards' new tests hold them.
The D7 guards keep their assertions and are outside every cut card's list.

### Decision: no aggregate figure, measured figures in the change description

The record sets no percentage: the cut takes what the method allows.
The change description states, per package, the D10 figures before and after: test lines and top-level tests at the merge base and at the tip, the `tier1` `git_calls` of `lym gate report`'s `package_costs` (before: 0, 5462 and 0; after: from `lym gate report --slug test-cut-dobby-batten`, with the `tier1` call naming the package and its `calls` entry as evidence), and battencli's per-row count of hub copies.
dobbyengine holds no `tier1` test after card 8 and reports none.

The `tier1` after figures of battencli and battenshed come from the one `tier1` gate call cards 17 and 22 have the session run, naming the package and no test filter.
The change description names that call and its `calls` entry in the same report, the one of this slug whose `start` is the latest before the row's `measured` time, with its `call_id` and test counts.
It names any task merged from the parent in between, `git-reads-in-process` and `loomcli-pair-beam-git-cut` among those to look for.
battencli's hub copies are counted over its test files at the merge base, read through `git show`, and at the tip:
each call of `copyHub`, `copyRegistered` or `beamHub`, a `beamHub` call not counting its inner `copyRegistered` again, and a call inside a table loop counted once per row of its table.

### Decision: the plan's tier0 estimate

The new and widened `tier0` tests add about 7 s to one `tier0` run, within the 60 s plan budget: about 0.1 s for each rule table, 1.7 s for card 8, 1.8 s for card 9, 0.5 s for card 14 and 1.4 s for card 21.
The cut cards remove more than that.
