---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "queueUpkeepOrder in finalize_queue.go holds the Backstop-then-Prune order, step 1b2a calls it through runQueueUpkeep, and TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes fails on a swap: with Prune first both dead entries are dropped, Backstop then finds the landed run unqueued and sets no outcome, so the kept list is empty. The way the test reaches that is a new defect, raised as F5."
  - id: F2
    status: resolved
    answer: "summary.md now names queueUpkeepOrder among the landingshed decisions and in Design decisions; its D3 claim holds once F5 is fixed."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
findings:
  - id: F5
    severity: BLOCKING
    class: design
    location: internal/landingshed/finalize_queue_test.go:201
    summary: "TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes is a new tier0 test that hand-writes the three landingqueue.BackstopSeams functions (ParentHolds, UpstreamLacks, WriteLanding), which internal/loomcli fills in production at landingdeps.go:432 over fabricengine; D3 and its acceptance criterion forbid a new tier0 test faking a seam another module fills, and PATTERN-test-stand-ins forbids adding such a stand-in."
    fix: "In internal/landingshed/finalize_queue_test.go (package landingshed), replace TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes with a tier0 test of the pure function alone, for example TestQueueUpkeepOrder_BackstopsBeforeItPrunes, asserting slices.Equal(queueUpkeepOrder(), []queueUpkeep{upkeepBackstop, upkeepPrune}) against that literal, and drop the landingqueue store, mark and BackstopSeams setup it no longer needs; keep the slices import, and drop the landingqueue import only if no other test in the file uses it (TestDecideQueueAction_PicksWhatTheRunDoesWithItsEntry does, so it stays). Update the file header's third line to say it pins the order of the queue upkeep a parent lock holder makes. The fixer's round-1 point that a literal-order test misses a swap of the two switch cases in runQueueUpkeep stands; that wiring is the caller's, whose proof over real git D4 lists as an accepted loss of the rules D3 extracts. Update the Design decisions line of _lym/landing/summary.md that names the removed test so it names the new one and says it pins the order. Unverified: that the new test fails when queueUpkeepOrder's slice is reversed, since this review edits no target file to try it; by its literal want it does."
  - id: F6
    severity: BLOCKING
    class: consistency
    location: internal/landingshed/finalize.go:571
    summary: "The round-1 fix of step 1b2a shrank internal/landingshed/finalize.go from 1711 lines to 1705, but its ratchet entry at cmd/lym/filelength_test.go:43 still reads 1711; PATTERN-file-length asks the shrinking change to lower the entry, and TestFileLength fails with the line \"internal/landingshed/finalize.go: 1705 lines, under its ratchet entry of 1711; lower the entry to 1705\"."
    fix: "In cmd/lym/filelength_test.go, change the fileLengthRatchet entry \"internal/landingshed/finalize.go\": 1711 to the file's line count after every other fix of this round lands, 1705 if F5's fix leaves finalize.go untouched, and keep the map's column alignment as gofmt leaves it. Bar: the entry equals `wc -l internal/landingshed/finalize.go`."
---

The round settles the focus's first entry this way:
the Backstop-then-Prune order of step 1b2a is now `queueUpkeepOrder` in `internal/landingshed/finalize_queue.go`, called from `landUnderLock` through `runQueueUpkeep`,
and its test does fail if the order is swapped.
I traced that through `internal/landingqueue/queue.go`:
`Prune` drops every dead entry with no outcome, and `Backstop` then reads the landed run as unqueued, skips `SetLanded` and removes the mark, so the test's kept list comes out empty.
The decision record has no ruling on this gap, and none is needed now.
What still blocks is how the test reaches that result (F5), plus the file-length ratchet that the fix broke (F6).

On the second focus entry:
`summary.md` now lists `queueUpkeepOrder` among the three decisions, and its D3 claim holds once F5 is fixed.
Its claim that it carries "D2 and D4 in full" reaches past the Goal, which takes three of D2's four critical effect kinds.
The study's outcome in `report.md` and `docs/research/README.md` names only two rules moved to pure functions, while the summary names three.
Both lie in hunks this round left untouched and are below BLOCKING, so the incremental rule bars raising either.

### [BLOCKING] The upkeep-order test fakes backstop seams that loomcli fills

**Location:** internal/landingshed/finalize_queue_test.go:201

**Issue:** The test builds a `Finalize` whose `Deps.Backstop` holds hand-written `ParentHolds`, `UpstreamLacks` and `WriteLanding` functions.
In production `internal/loomcli/landingdeps.go:432` fills these from `fabricengine` (`IsAncestor`, `CommitExists` and the ledger write).
Under PATTERN-test-stand-ins a function in a seam field that another module fills is a stand-in for that module.
D3 says no new tier0 test fakes such a seam, and its acceptance criterion repeats it.
The test is also not the table over facts that D3 describes; the pure function it should pin, `queueUpkeepOrder`, takes no input, so the test should assert its literal result.

### [BLOCKING] finalize.go shrank below its ratchet entry

**Location:** internal/landingshed/finalize.go:571

**Issue:** `git show 2b4955efc^:internal/landingshed/finalize.go | wc -l` reads 1711 and the file now reads 1705.
`cmd/lym/filelength_test.go:43` still lists 1711, and that file's `fileLengthFailures` reports any listed file under its entry as a failure (see its `ListedShrankStillPastCap` row).
The guard runs at landing, so this break would fail the landing.
The file staying within the ratchet, which the focus asked about, holds; the entry not being lowered is the defect.
