---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/boltreplay_integration_test.go:317
    summary: "TestBoltReplayByEntry now calls t.Parallel while it points the process-wide logger at a buffer through logcapture.Capture, against PATTERN-test-speed's rule that a test calls t.Parallel unless it touches process-global state; its comment's claim that no other test of the package reads the logger's output is false, since spawn_linux_test.go captures it too."
    fix: "Take the log capture out of the parallel test. Move the replayStep AFieldChangedOnBothSidesKeepsOriginsValueAndTagsTheLocalCommit (boltreplay_integration_test.go:351) out of TestBoltReplayByEntry into the serial TestBoltReplay_UnderAReplacedBoardReplayer, as a third step of its f.runInOrder. Call logcapture.Capture(t) in that serial test, before runInOrder, and read the lines with f.logLinesSince. Then delete the logs := logcapture.Capture(t) line (boltreplay_integration_test.go:320) and the doc line about the process-wide logger from TestBoltReplayByEntry, and keep its t.Parallel. Unverified: that the moved step passes on the hub the two stand-in steps leave. The step's own shareBoard pushes a fresh base first, and the emptyEntryLedger stand-in is restored at the end of step 2's subtest. If the step fails there, give it a hub of its own inside the serial test, or drop t.Parallel from TestBoltReplayByEntry and restore its base comment naming the logger."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/originreconcile_integration_test.go:188
    summary: "Folding the ended-run cases into one hub-wide reconcile loosened two checks that exist at the base, with no Loosened-Check trailer on any commit. The pruned raddle row (base asserted EntryActive) now checks only that the entry is not ended. The removed and removedraddle rows no longer assert outcome.Removed."
    fix: "Add two fields to the endedRow struct: wantState fabriclayout.EntryState, and wantRemoved bool. In requireEnded, replace the ended check with outcome.State == tt.wantState, and check outcome.Removed == tt.wantRemoved when the row is ended. Set the rows of the first hub-wide subtest as follows. pruned: EntryActive. land, raddlefile and mine: the state each read at the base, which is not ended; take it from one run of the test. raddleback, removed and removedraddle: EntryEnded with wantRemoved true. Set the second subtest's rows (landed, dirty, ghost, finalize, snapshot) to EntryEnded, with wantRemoved true only for the rows whose pair the teardown removes (landed, finalize, snapshot). Unverified: the exact states of land, raddlefile and mine, and that the restored assertions fail once the reconcile's decision is broken."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/research/README.md:453
    summary: "The study's index entry and its preamble outcome record internal/fabriccli's rewrite and name another task, `ts-fabriccli`. That rewrite is not in this branch's base, since 12bd72102 is not an ancestor of 94bcd75c9. No goal point asks for the text. main's own versions of both lines already carry the fabriccli and beamcli outcomes, so these lines will conflict at landing."
    fix: "In docs/research/README.md:453, cut the clause \"`internal/fabriccli`'s tier1 scenarios were cut (`ts-fabriccli`); \" so the outcome reads: open; `internal/boardengine`'s tier1 hubs were cut and shared; no other ranked package has been acted on yet. In docs/research/speed/test-time-remeasure-2026-12-06/report.md, delete the outcome line that names `internal/fabriccli` and `ts-fabriccli`. The outcome then holds this package's line and the closing no-other-package line. Merging with the parent later joins main's fabriccli and beamcli wording to this package's clause."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/holdwrite_integration_test.go:160
    summary: "No test now shows that a refused adopt writes nothing to origin, a guard on the hold record. The deleted TestWriteAdopt and FixHold and ClearHold refusal rows checked that origin's head stayed put. The new tier0 rows check only the in-memory store, so a shell that saved or committed after planAdopt refuses would pass every test."
    fix: "In TestHoldWrites, at the end of the subtest AnAdoptItsFixItsClearAndAPlainHoldEachLandOnOriginBeforeTheyReturn, right after the repeat check (line 160 onward), add a refused adopt. osl46's plain hold now stands on the fixture, so call WriteAdopt(f.boardDir, adopt(here, \"beamer\")). Require a *HoldRefusal naming osl46 through requireHoldRefusal, and assert gitkit.RevParse(t, f.bare, \"main\") still equals the head read before the repeat. This reuses the fixture and builds no new hub."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/ownerset_integration_test.go:340
    summary: "pushOwnerCommit's shell branches after the retry are no longer driven by any test. Its startPusher branch keeps a deferred claim committed locally for the board pusher, and its no-retry branch returns the lym board sync refusal. The deleted DeferredPush_ClaimPushStillAheadIsKeptForTheBoardPusher and DeferredPush_PushStillAheadIsRefused rows pinned them. afterOwnerPush's tier0 rows cover only the decision, so a shell that dropped a deferred claim, a run-state write, would pass."
    fix: "Turn DeferredPush_RetriedPushLands into a table over two rows on fixtures of their own. RetriedPushLands releases the lock on the first wait, as now. ClaimPushStillAheadIsKeptForTheBoardPusher sets req.Claim = RunStatus(\"running\", \"Worktree-Create\") and never releases the lock; it asserts one wait of a second, a nil error, Recorded equal to [beamer], beamer's status equal to the claim in gitkit.Git(t, f.boardDir, \"show\", \"HEAD:\"+boardFile), and beamer's status empty in gitkit.Git(t, f.bare, \"show\", \"main:\"+boardFile), as the base row did. Unverified: that SpawnSync stays a no-op in the test binary, as TestBoard_SetStatusPushed's doc says of the detached sync."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: internal/boardengine/pushreplay_integration_test.go:145
    summary: "Several assertions that exist at the base were narrowed, with no Loosened-Check trailer. Three tests alone on their hub filter the hub's failed-push records by branch: APrimeRecordsPushRejectedAfterThisMachinesFinalize, AnEntryNotEndedWritesAGoneRecordAfterTheBackoff and AnUnreachableOriginRestoredDuringTheBackoff. The ledger-loss step narrows its tag list to set-aside/replayer/*. TestEndedSetOnOrigin narrows to set-aside/<slug>/*. The landed pair's mutation check drops the order of the board's KindRepoAdvanced."
    fix: "In the three pushreplay tests alone on a hub (lines 145, 253 and the test at line 307), assert over every record fabricengine.ListFailedPushes(h.Location.HubPath) returns instead of failedPushesOn. In boltreplay_integration_test.go:306, list set-aside/* and assert it equals the restore-failed tag of step 1 followed by wantTag; carry step 1's tag out through a variable of the enclosing test. In endedset_integration_test.go:61, list set-aside/* and assert it equals every tag the rows have made so far, kept in a slice outside the loop. For the landed pair's mutation filter (originreconcile_integration_test.go:336), which a shared hub forces, add a commit to the range whose message carries a Loosened-Check: trailer naming that filter and its cause. Unverified: the order git tag --list prints the accumulated tags in; sort both sides if it differs."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/holdwrite.go:211
    summary: "FixHold and ClearHold call takeHoldSetterHook(boardDir) as an argument, so a stored test hook is removed even when commitBoardWriteAndPush returns before its beforePush. That happens on the skip variables, a refused write or a skipped pull. The hook is then lost without running, where the base hook stayed until it ran."
    fix: "At holdwrite.go:211 and holdwrite.go:243, pass func() { if hook := takeHoldSetterHook(boardDir); hook != nil { hook() } } as the beforePush argument instead of takeHoldSetterHook(boardDir), so the hook is taken only when the push is reached."
---

### [BLOCKING] A parallel test redirects the process-wide logger

**Location:** `internal/boardengine/boltreplay_integration_test.go:317`

**Issue:** At the base, `TestBoltReplayByEntry` was serial "because it points the process-wide logger at a buffer".
The diff adds `t.Parallel()` and keeps `logcapture.Capture(t)`, which calls `logger.SetOutput` for the whole process.
`PATTERN-test-speed` ("Tests run in parallel") gives touching process-global state as the reason a test stays serial.
`spawn_linux_test.go` stays serial for that reason.
The new comment says no other test of the package reads the logger's output, which `spawn_linux_test.go:51` disproves.
No `Pattern-Departure:` trailer explains the change.

### [MEDIUM] The shared ended-runs reconcile drops two base assertions

**Location:** `internal/boardengine/originreconcile_integration_test.go:188`

**Issue:** `requireEnded` checks only whether each entry is ended.
The base test "A raddle run standing at Raddle-File whose done entry origin then pruned is not ended" required `EntryActive`, and the `removed` rows required `outcome.Removed`.
Both checks are gone, and no commit of the range carries a `Loosened-Check:` trailer.

### [MEDIUM] The study edits record another task's change and name it

**Location:** `docs/research/README.md:453`

**Issue:** Both outcome edits add the `internal/fabriccli` rewrite and its task name `ts-fabriccli`.
That rewrite is not in this branch's base, and no goal point asks for it.
A repository document naming another task of the tooling is a finding under the rubric.
`main` already holds its own wording for these lines, with the `beamcli` outcome too, so this branch's lines will conflict at landing.

### [MEDIUM] No test shows that a refused hold write leaves origin untouched

**Location:** `internal/boardengine/holdwrite_integration_test.go:160`

**Issue:** The base tests checked origin's head after an adopt, fix or clear refusal.
The new tier0 rows check only the in-memory holds.
A shell that saved after a refusal would corrupt the hold record and pass.

### [MEDIUM] The deferred-push shell branches are not driven

**Location:** `internal/boardengine/ownerset_integration_test.go:340`

**Issue:** `afterOwnerPush` is tested at tier0, but no test now runs `pushOwnerCommit`'s `startPusher` branch, or its return of the refusal after a retry.
The change description says every other behaviour the old tests pinned is still covered.
The deleted `DeferredPush_*` rows contradict that claim.

### [LOW] Narrowed assertions without a Loosened-Check trailer

**Location:** `internal/boardengine/pushreplay_integration_test.go:145`

**Issue:** Hub sharing forces some of these narrowings.
Three pushreplay tests are still alone on their hub and narrow anyway.
The tag-list narrowings could stay exact, since the earlier steps' tags are known.

### [NIT] A test hook is taken before the push is known to run

**Location:** `internal/boardengine/holdwrite.go:211`

**Issue:** Go evaluates the argument before `commitBoardWriteAndPush` runs, so an early return discards the stored hook.
This affects test fixtures only.

## Rejected

- The code-scope lens's LOW on the 8 s target: the change description gives both final tier1 runs, 15.6 s and 7.6 s, and says the slower one missed the target. The goal sets the target and how to measure, and the runs follow that method. No change to the diff can remove another workload's load on the machine.

## Notes on the focus directives

- `ownerplan.go` against the removed code: every branch, refusal and save order is kept, and nothing in the file does I/O. `WriteAdopt` now saves once on one loaded store, where the base loaded it three times; it saves in the same cases and writes the same files.
- Tier0 rows assert literal expected values. The settle rows run against the store the plan wrote, but every expected value is a literal.
- Shared rigs: the hubs, branches and stand-in replayers are per test or serial. The only process-global state touched in parallel is the logger (F1). The replayers are registered once and never restored, and the one test that swaps a replayer is serial, so it ends before any parallel test resumes.
- Timings: two runs per tier, before and after, are given with their test counts. The counts show the runs reached the changed tests. The `two-way` door and the `board` blast radius fit a refactor that changes no record format.
