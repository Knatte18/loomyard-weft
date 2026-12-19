---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/01-dobby-chase-rules.md#nextChaseMove
    summary: "nextChaseMove's single chaseMove answer cannot carry daemon.chaseStall: its moves depend on effect results (nudgeFirst's waiting and outcome, offerPiecer's answer, sendOrch's error), one call can post, resend the orch line and chase again, and the piecerInFlight hold and the OrchSentAt field have no input"
    fix: "In card 1, either narrow nextChaseMove to the decisions that precede every effect and say the method keeps the rest in today's order, or define the answer as a sequence of steps. Under the first option, nextChaseMove answers hold (HeldAt set, or not yet due by stallElapsed against chaseDue from Since or LiftedAt), first chase (with whether piecerTakesStall holds), or chased. For a chased stall it answers post due, orch resend due (PostedAt set and OrchSentAt zero) and chase again due as three separate booleans, not one move. The method keeps, in today's order and outside the function: nudgeFirst and its waiting return, offerPiecer, the sendOrch fallback with its ErrNoOrchStrand rule, the d.piecerInFlight(slug, stall.Key) check ahead of the chased branch, postStall, the resend and chaseAgain. Name OrchSentAt among the StallState fields the function reads, and drop the paused parameter, which only nudgeFirst uses. Unverified: that TestKnockOffs_StallChase's cases all fit those answers, since its body was not read."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/02-dobby-stall-rules.md#judgeOverrun
    summary: "Card 2's facts force reads and side effects that today run only under a short cut: judgeOverrun takes bound, so overrunBound and timingMedians (a TimingMedians seam call, a state write, mediansTried) run even below overrunFloor or on a keep branch, and settlingLive and DriverAlive, which can fail, are read before rules that today read them only conditionally"
    fix: "In card 2: (1) judgeOverrun takes no bound; it answers keep, keep-if-chased, nothing or open-if-past-bound, and daemon.readRunningStalls calls overrunBound only on the last answer, as runstall.go does today. Alternatively bound becomes a func() time.Duration that the rule calls only past overrunFloor. (2) Say that daemon.readStopStall calls settlingLive only when orphanedAttempt finds an attempt or the stop is unstamped (stopstall.go:102-109), and that stopStalls receives the answer only then. (3) Say that daemon.readRunStall reads DriverAlive only for a running child with a nonzero RespawnCap. (4) runStallFacts must also carry the halt key, the lifted time used by carry, and the stop stalls readStopStall found, whose failure with an unstamped halt or a held stop stall returns ok=false before the call. List those fields in the Intent."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/03-dobby-start-rules.md#firstPassOutcome
    summary: "firstPassFacts' \"whether the catch-up can answer\" is the result of oweCatchUpForStart, which calls d.oweCatchUp and writes originStops, and the board-push outcome rests on syncBoardForStart, which runs SyncBoard and writes the start record; both run today only in their switch position and fall through to the refusal when false, and the fact \"whether the previous exit was the same\" matches no branch of firstPassExited"
    fix: "In card 3, firstPassOutcome answers from the side-effect-free facts only: claimed (StatusExists, read error mapped to true), and the exit mapped to covered, driver live, origin wait, board push deferred, success or other. daemon.firstPassExited keeps calling oweCatchUpForStart only for the origin-wait answer and syncBoardForStart only for the board-push answer, and on a false result goes on to the refusal, as starts.go:752-809 does. The originStops forgetting and the BoardSynced reset stay ahead of the call in the method. Drop the fact \"whether the previous exit was the same\". Rows hold one case per answer, and the origin-wait and board-push fallthroughs stay with the pass flow of card 8."
  - id: F4
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/03-dobby-start-rules.md#fastLaneOrder
    summary: "fastLaneOrder's going set is not something daemon.fastLaneFirst reads: the project-run-going check is per candidate inside startReady's loop (projectRunGoing over d.flights, which startFirstPass grows within the tick), so a set computed before the loop would let a second lane task of one project start in one tick; the signature also lacks the worktree name readyToStart takes"
    fix: "In card 3, change fastLaneOrder to func fastLaneOrder(tasks []TaskView, lanes []string, worktree string) ([]TaskView, int). It is fastLaneFirst's loop over lanes and readyToStart(task, worktree, false), with no going set. Correct the Intent to say that daemon.fastLaneFirst passes d.fastLanes(tasks) and d.geom.WorktreeName, and that startReady keeps its per-candidate projectRunGoing check unchanged. Replace the row \"a lane with a run going stays in place\" with rows over lanes and readiness, and leave the run-going case to card 8's pass flow."
  - id: F5
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/18-shed-innerrun-rules.md#binaryRestepAction
    summary: "binaryRestepAction over pre-read restepFacts cannot keep innerRunProducer.binaryRestep: the method advances its backoff (nextAt, interval) before any seam read, resets attempts and the interval when the build changes between reads, reads each seam only after the earlier one let it through (each failure is a logged skip), and its skips also cover the state, restep-off or HandBack, ownedBy, the backoff, driverAtWork and dirty paths, which the card neither lists nor gives facts for"
    fix: "In card 18, either keep binaryRestep's read sequence in the method and move only its terminal choice, or drop binaryRestepAction and keep the re-step's cases in card 21's inner-run flow. The terminal choice is restepRecorded, the dirty paths and binaryRestepAttemptCap, as a func over (changed, recorded, dirty bool, attempts int). If a function stays, the Intent lists every skip in code order (state not blocked or failed; restep off or HandBack; owned elsewhere; backoff not due; DriverStrand not none; driverAtWork; build unchanged; recorded; dirty; cap). It also says each seam is read only once the earlier checks passed, and that the backoff and build-reset mutations stay where binaryRestep makes them today (innerrun_binaryrestep.go:74-95)."
  - id: F6
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/13-batten-arm-rules.md#windowReopens
    summary: "Across cards 4, 5, 12, 13 and 18 a rule takes facts its method reads today only under a short cut, and the card does not keep the short cut, so a read error or a seam call moves: batchedClass (LoadConfig only for a batchable class), judgeTriageAgent (agentDeadline's UsageLimitWaitWithin only once no report reads), listingCurrent (ReadListing only for a live, unignored dobby), runViewFlags (hubChildReachedParent only while paused), windowReopens (windowClosed and battenSwitch errors returned, only after an unattached client), continuePassReason (a status decode failure is a plain error, not a refusal), respawnStep (progressTime only for a running, unconfirmed run whose driver is not at work)"
    fix: "Add to each of cards 4, 5, 12, 13 and 18 the rule card 12 already states for driveFacts: the method reads each fact only at the point it reads it today and only when every earlier check passed, an unread fact holds a value the rule never consults, and a read error stays in the method at today's point. Name the sites. Card 4: deliversBatched checks hubevents.BatchableClasses before LoadConfig (reportflush.go:54-65). Card 5: concludeTriageAgent calls agentDeadline only after the written-and-readable cases (triageagent.go:174-209). Card 12: DobbyViewReader.runs reads the listing only when alive && !ignoreListing (dobbyviewreader.go:146-231), and dobbyRunViews reads reached-parent only for a paused run. Card 13: reopenWindow returns windowClosed's and battenSwitch's errors after the attached check (window.go:395-409), and refuseContinuePass returns the decode failure as its plain error (arm.go:279-282), so neither becomes a boolean fact. Card 18: Call reads progressTime only in the branch it does today (innerrun.go:377-401)."
  - id: F7
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/14-batten-tier0-rig-wiring.md#TestBattenCLI_ActsOnEachMovedRule
    summary: "Card 14's account of the tests it deletes drops checks no row or case holds: TestPreDriveCheck's seeded admit (running Worktree-Create status, row-notice marker cleared), its missing-seed refusal on both hooks (KindBusy, the fresh-start way forward suffix, no status) and its built-shed Step refusal (no producer called, status unchanged); TestBattenRun_RefusesWhileAPauseCoversTheSlug's parked-verdict refusal, failed-read refusal (\"board is gone\", lym batten run some-slug) and act verdict going on to the status check"
    fix: "In card 14, add to TestBattenCLI_ActsOnEachMovedRule's case list: a seeded run with no cancel marker seeds a running Worktree-Create status and clears the row-notice marker; a missing seed refuses battenPreStep with KindBusy and battenPreRun, each ending in the fresh-start way forward, with no status written; a held cancel marker refuses the built shed's Step with no producer called and the status unchanged; a parked verdict refuses with its parked way forward; a failed runVerdict read refuses naming the re-run; an act verdict goes on to seed the status. Correct the deletion list: TestPreDriveCheck's four subtests are not all preDriveStopOf rows; name each subtest and its case. Unverified: that each moved assertion still fails once the code it covers is broken."
  - id: F8
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/14-batten-tier0-rig-wiring.md#TestBattenCLI_ActsOnEachMovedRule
    summary: "D3 gives battencli's wiring test one case per rule D1 moves out of a wired tier0 test, but card 14 holds only card 13's rules: card 11's catchUpRefusalOf comes out of the code TestRunCmd_ResumeDispositions' catch_up_ rows drive (run_test.go:329-361), and card 12's countsInHubSlots out of the code TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone drives (hubslots_test.go:58), and no card gives either its wiring case"
    fix: "In card 14, add 11-batten-beam-catchup-rules and 12-batten-dobby-read-rules under **After:**. Add a case per rule. A catch-up that answers ErrOriginUnreachable, a boardengine RegistrationError or another error refuses battenPreRun with that refusal's message and way forward, and exits PassExitOriginWait for the unreachable origin, over newFakeReceiver's catchUp seam as TestRunCmd_ResumeDispositions does. HubSlots over one on-disk hub counts a run that holds a slot and leaves out one that holds none. Name in card 17 that these cases cover TestRunCmd_ResumeDispositions' catch_up_ rows and TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone. Checked with validate-plan --overlay: the After change adds no blocking finding."
  - id: F9
    severity: BLOCKING
    class: scope
    origin: lens:repo-invariants
    location: _lym/plan/13-batten-arm-rules.md
    summary: "Cards 13 and 18 shrink arm.go and innerrun.go, which cmd/lym/filelength_test.go's fileLengthRatchet pins at 1106 and 1225, and the ratchet fails a listed file under its entry (\"under its ratchet entry of %d; lower the entry to %d\", filelength_test.go:85), but neither card lists the map"
    fix: "Add `cmd/lym#fileLengthRatchet` under **Edit:** in card 13 and in card 18. Each card's Intent then says it lowers the internal/battencli/arm.go entry (card 13) or the internal/battenshed/innerrun.go entry (card 18) to the file's new line count, and removes the entry if the file falls to the cap or under. Checked with validate-plan --overlay, together with F8's After change: no new blocking finding."
  - id: F10
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/09-dobby-loop-daily-flows.md#TestLoopFlow_LocksWakesReexecsCatchesUpAndExits
    summary: "Card 9 deletes loop_test.go:481 (a record with this pid and other ticks is a fresh start, refused without a notice and without waiting the re-exec wait), but no step writes such a record; steps 1 and 2 also drop checks of the subtests they replace (:192: no tick, no Locked call, the refusal on the log path unrotated; :418: no Locked call, the refusal unrotated)"
    fix: "In card 9, step 1 writes a record with this pid and other start ticks, holds the lock, sets FreshLockWait 20 ms and ReexecLockWait one minute. It asserts ErrDobbyRunning, no state rewrite, no tick, no Locked call, no notice, and the refusal line on the log path with rotate false. A wait of the re-exec length then fails against the harness's one-minute context. Step 2 also asserts no Locked call and the refusal line unrotated."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/09-dobby-loop-daily-flows.md#releaseLoopLockAfterHold
    summary: "Card 9 drops releaseLoopLockAfterProbeGrace's runtime check that the hold outlasts the start's wait (loop_test.go:729) and adds none, so a step that leaves FreshLockWait at zero waits lock.ProbeGrace (250 ms, internal/lock/lock.go:16), past the 100 ms hold, and step 5 still passes on a start misread as fresh"
    fix: "In card 9, releaseLoopLockAfterHold fails the test unless h.deps.FreshLockWait is nonzero and below loopLockHold, checked before it takes the lock, in place of the old ProbeGrace check."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/09-dobby-loop-daily-flows.md#TestRun_LockOwnerAndWakeups
    summary: "Card 9's step 6 holds the burst, the long-sleep and the re-exec subtests of TestRun_LockOwnerAndWakeups (loop_test.go:262, :281, :549), but the card leaves those subtests to the redundancy report, which judges top-level tests only, and the top-level test stays for its owner subtests, so two tests cover one behaviour"
    fix: "In card 9, add the subtests at loop_test.go:262 (a burst of five events runs one tick), :281 (a sleep past a minute owes a full pass) and :549 (a failed re-exec writes its line and one notice) to the list TestRun_LockOwnerAndWakeups loses, naming step 6 as their holder. Step 6 asserts each check they assert: one tick, the recorded sleep and the full pass owed, and the failed re-exec's line and one notice with the loop going on. Alternatively, drop step 6 and leave those subtests standing."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:affected-set
    location: _lym/plan/10-dobby-cut.md
    summary: "The decision record's Scope repoints Go comments in the three packages that name a deleted or renamed test, but cards 10, 17 and 22 search only pattern/ for each deleted test's name, and cards 9, 14 and 16 name no comment search for the tests and subtests they delete"
    fix: "In cards 10, 17 and 22, the completeness proof becomes a grep -rn for each deleted test name over pattern/ and over the card's package's .go files; each hit outside the deleted test's own doc comment is pointed at the row or flow that now holds the rule. In cards 9, 14 and 16, add the same package search for the tests and subtests each deletes."
  - id: F14
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/17-batten-cut.md
    summary: "Card 17 keeps any wired tier0 test the report names as the only holder of a rule and records it as a departure from D3 in the change description, but D3 keeps only pure table tests, the D7 guards and one wiring test in battencli's tier0, and no Added after Discussion entry licenses such a departure"
    fix: "Parent ruling needed: either record an Added after Discussion entry that a wired tier0 test the redundancy report keeps as a rule's only holder stays, named in the change description, or rule that card 17 moves each such test's case into TestBattenCLI_ActsOnEachMovedRule or a table row before it deletes the test. Card 17's step 3 then follows the ruling."
  - id: F15
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/07-dobby-rig.md
    summary: "Card 7's Move list leaves out types its moved constructors return and fakes its options wire, among them intakeHarness, tidyHarness, piecerFake, piecerShuttleFake, triageAgentShuttleFake, and the archive tag expiry, Bolt squash and cache trim harnesses that withDailyJobs builds on, so rig_test.go depends on files card 10 may delete"
    fix: "In card 7, add under **Move:** internal/dobbyengine#intakeHarness, #tidyHarness, #piecerFake, #piecerShuttleFake and #triageAgentShuttleFake. Also move #archiveTagExpiryHarness, #newArchiveTagExpiryHarness, #boltSquashHarness, #newBoltSquashHarness, #cacheTrimHarness and #newCacheTrimHarness, the last six out of **Uses:**. Name their source files in the Intent's file list. Unverified: which further fakes the kept flows of cards 8 and 9 use, since their bodies are not written yet."
  - id: F16
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/13-batten-arm-rules.md
    summary: "Card 13 says pause-scope matching stays in the method ahead of actRefusalKindOf at arm.go:944-947, but those lines are battenPreStepUnmarked's status read and refuseByAct matches no scope (the cover comes from the runVerdict seam's ReasonPauseCovers); it also gives windowReopens a statusFound input no state reaches (reopenWindow's one caller is battenPreRun's found branch) and says reopenWindow keeps a reconcile it does not run"
    fix: "In card 13, replace the pause-scope sentence with: the cover is the runfsm verdict's ReasonPauseCovers, which the runVerdict seam reads ahead of actRefusalKindOf. Drop windowReopens' statusFound parameter and the row \"a fresh start with no status\". Say that the reconcile runs in battenPreRun, not in reopenWindow."
  - id: F17
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/14-batten-tier0-rig-wiring.md
    summary: "Card 14 names too few callers of the moved helpers (newFakeReceiver has callers in twelve test files, wiredPrime in reopen_window_test.go too), and it names no file for TestBattenCLI_ActsOnEachMovedRule, while the only file it creates, rig_test.go, is support-only and may hold no test function"
    fix: "In card 14, say that every caller of the moved helpers is in package battencli and keeps compiling, without the partial list. Name the file that holds TestBattenCLI_ActsOnEachMovedRule: a new tier0 file such as internal/battencli/wiring_test.go under **Create:**, or an existing tier0 file such as run_test.go."
  - id: F18
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/03-dobby-start-rules.md#backoffWaits
    summary: "Card 3 says backoffWaits resets on a fingerprint other than the attempt's, but startReady resets only when the attempt's fingerprint is non-empty and differs"
    fix: "In card 3, state the reset as: the attempt's EntryFingerprint is non-empty and differs from the task's. Add the row \"an attempt with no fingerprint is not reset\"."
---

The plan carries the decision record's D1 candidates, the D3 flows, D4, D8 to D10 and the added entries' one-cut-card-per-package method, and its tier0 estimate matches its cards (about 6.5 s against the stated 7 s).
Its weak point is the one the focus named: several rule cards describe a pure function over facts read before the call, where the method today reads lazily, interleaves effects, or decides on an effect's result.
Moved as written, those cards change behaviour, against the record's first Constraint.

### [BLOCKING] Chase move cannot be one answer

**Location:** `_lym/plan/01-dobby-chase-rules.md#nextChaseMove`

**Issue:** `daemon.chaseStall` (`knockoff.go`) asks `nudgeFirst`, then `offerPiecer`, then falls back to `sendOrch`, and each step's answer decides the next.
In the chased branch one call can post the stall, resend the orch line while `OrchSentAt` is zero, and chase again.
It also holds while `d.piecerInFlight` reads true, a seam read with no input in the proposed signature.
The guard-reach lens raised the `piecerInFlight` part.

### [BLOCKING] Stall facts move reads and the medians side effect

**Location:** `_lym/plan/02-dobby-stall-rules.md#judgeOverrun`

**Issue:** Today `readRunningStalls` calls `overrunBound` only in the `stood >= overrunFloor` case, after the keep and at-work cases (`runstall.go:147-226`).
`overrunBound` calls `timingMedians`, which can call the `TimingMedians` seam, set `mediansTried` and write the state record (`runstall.go:296-326`).
Passing `bound` into `judgeOverrun` makes those run on every tick of a running child.
`settlingLive` and `DriverAlive` move the same way: both can fail, and each is read today only on a narrower path (`stopstall.go:102-109`, `knockoff.go` `readRunStall`).
The guard-reach lens raised those two reads.
`runStallFacts` as listed also lacks the halt key, the lifted time and the stop stalls the method passes to `carry`.

### [BLOCKING] First-pass outcome rests on side-effecting calls

**Location:** `_lym/plan/03-dobby-start-rules.md#firstPassOutcome`

**Issue:** `oweCatchUpForStart` calls `d.oweCatchUp()` and records an origin stop (`starts.go:811-829`).
`syncBoardForStart` runs `Deps.SyncBoard` and writes the start record (`starts.go:832-861`).
Both run only for their own exit code, and a false answer falls through to `refusedStart`.
As facts read first they would owe catch-ups and sync the board on unrelated exits.
The guard-reach lens raised the fact that matches no branch.

### [BLOCKING] Fast-lane going set is not read where the card says

**Location:** `_lym/plan/03-dobby-start-rules.md#fastLaneOrder`

**Issue:** `fastLaneFirst` (`starts.go:308-320`) orders by lanes and `readyToStart` alone.
The rule that a project with a run going takes no second slot ahead of the queue is checked per candidate in `startReady` through `projectRunGoing`.
That check sees flights `startFirstPass` adds earlier in the same loop.

### [BLOCKING] Binary re-step reads are interleaved with state changes

**Location:** `_lym/plan/18-shed-innerrun-rules.md#binaryRestepAction`

**Issue:** `binaryRestep` (`innerrun_binaryrestep.go:74-95`) advances `p.restep.nextAt` and doubles the interval before its first seam read.
It reads `DriverStrand`, then `driverAtWork`, `ChildBuildChanged`, the marker and `ChildDirtyPaths`, each only when the previous one let it through.
When the build moved, it resets the attempts and the interval between reads.
`restepFacts` names four of these reads and neither `driverAtWork` nor the mutations.

### [BLOCKING] Read short cuts dropped across rule cards

**Location:** `_lym/plan/13-batten-arm-rules.md#windowReopens`

**Issue:** This is one method gap across cards 4, 5, 12, 13 and 18, filed once.
Card 12 states the rule for `driveFacts` and `hubSlotFacts`, and the other facts structs lack it.
Each site in the summary was read: `reportflush.go:54-65`, `triageagent.go:174-209`, `tidy.go:61-68`, `dobbyviewreader.go:146-231`, `dobbyreads.go:470-484`, `window.go:66-423`, `arm.go:533-568` and `innerrun.go:377-401`.
The guard-reach lens raised the card 13 instances.

### [BLOCKING] Deleted wired tests lose checks

**Location:** `_lym/plan/14-batten-tier0-rig-wiring.md#TestBattenCLI_ActsOnEachMovedRule`

**Issue:** `predrive_test.go:54-176` was read whole.
Its first subtest asserts the seeding's side effects.
The third asserts the missing-seed refusal's way forward on both hooks.
The fourth drives `BuildShed().Step` under a held cancel marker.
None of these is a `preDriveStopOf` row, and no listed wiring case holds them.
`pausehold_test.go:62-100` holds the parked-verdict and failed-read refusals with their way forward, and an act verdict that goes on.
The card's list carries neither refusal, though D6 keeps a refusal's message and way forward asserted wherever a kept test reaches it.

### [BLOCKING] D3 wiring cases missing for cards 11 and 12

**Location:** `_lym/plan/14-batten-tier0-rig-wiring.md#TestBattenCLI_ActsOnEachMovedRule`

**Issue:** D3 sets battencli's `tier0` shape: pure tables, the D7 guards, and one wiring test with one case per rule D1 moves out of a wired `tier0` test.
`TestRunCmd_ResumeDispositions` (`run_test.go:257`, `tier0`) drives `catchUpFailure` through the receiver fake, and its `catch_up_` rows assert the three refusals card 11 moves into `catchUpRefusalOf`.
`TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone` (`hubslots_test.go:58`, `tier0`) drives `HubSlots` over a hub on disk, whose per-run rule card 12 moves.
Card 14's wiring test has no case for either.

### [BLOCKING] Ratchet entries must be lowered

**Location:** `_lym/plan/13-batten-arm-rules.md`

**Issue:** `cmd/lym/filelength_test.go:24-25` says a listed file's entry is lowered to its new count as it shrinks, and `:84-85` fails a file under its entry.
Cards 13 and 18 shrink `arm.go` and `innerrun.go` and list no edit of the map, so neither passes its gate.
The record's Scope puts other packages' tests out of scope, but its Constraints bullet and `PATTERN-file-length` require the entry to follow the shrink.
The constraint wins, so this is raised as `scope`, not as a ruling for the parent.
The repo-invariants lens raised this finding.

### [MEDIUM] Loop flow misses the other-ticks fresh start

**Location:** `_lym/plan/09-dobby-loop-daily-flows.md#TestLoopFlow_LocksWakesReexecsCatchesUpAndExits`

**Issue:** `loop_test.go:481-499` writes a record with this pid and the ticks `other`, sets a ten-minute re-exec wait, and asserts a refusal with no notice inside the minute.
That pins the wiring from `ReadsAsReexec` to the fresh path under a held lock.
Step 1 holds the lock with no record, so no step holds that rule.

### [MEDIUM] Hold guard dropped

**Location:** `_lym/plan/09-dobby-loop-daily-flows.md#releaseLoopLockAfterHold`

**Issue:** The guard-reach lens raised this; `lock.ProbeGrace` is 250 ms (`internal/lock/lock.go:16`), and the new hold is 100 ms.

### [MEDIUM] Step 6 duplicates kept subtests

**Location:** `_lym/plan/09-dobby-loop-daily-flows.md#TestRun_LockOwnerAndWakeups`

**Issue:** The test-economy rule admits no second test of one behaviour.
The redundancy report cannot remove a subtest, and card 10 deletes subtests only where a card names them.

### [MEDIUM] Comment citations not searched in the packages

**Location:** `_lym/plan/10-dobby-cut.md`

**Issue:** The affected-set lens raised this.
Today the comments in the three packages that name another test are `pauselift_test.go:140` and `wire_test.go:782`.
`wire_test.go:782` names a kept flow.
`pauselift_test.go:140` names `TestChildStartArgs_DoNotWaitForThePark`, which no package defines; it was stale before this change, so it is not a finding here.

### [MEDIUM] Kept wired tier0 tests depart from D3

**Location:** `_lym/plan/17-batten-cut.md`

**Issue:** Step 3 of card 17 licenses a `tier0` shape D3 rules out.
The added entry makes the report the proof of no lost rule, but it does not say that a kept wired test survives in `tier0`.

### [MEDIUM] Rig move list incomplete

**Location:** `_lym/plan/07-dobby-rig.md`

**Issue:** The declarations sit in `intake_test.go:40`, `tidy_test.go:27` and `:66`, `piecer_test.go:30` and `:40`, `triageagent_test.go:38`, `archivetagexpiry_test.go:19` and `:36`, `boltsquash_test.go:19` and `:33`, and `cachetrim_test.go:19` and `:36`.
D2 has `rig_test.go` hold every harness and fake a kept test needs, and `withNotices`'s and `withDailyJobs`' fakes are such fakes.

### [LOW] Card 13's code claims

**Location:** `_lym/plan/13-batten-arm-rules.md`

**Issue:** `arm.go:938-950` is the status decode and state switch of `battenPreStepUnmarked`.
`refuseByAct` (`arm.go:673-697`) switches on the verdict's `Reason`.
The guard-reach lens raised the `statusFound` part.

### [LOW] Card 14's helper callers and test file

**Location:** `_lym/plan/14-batten-tier0-rig-wiring.md`

**Issue:** The affected-set lens and the repo-invariants lens raised these; `PATTERN-test-speed.md:33` makes a support file hold no test function.

### [LOW] Backoff reset condition

**Location:** `_lym/plan/03-dobby-start-rules.md#backoffWaits`

**Issue:** `startReady` resets only when `attempt.EntryFingerprint != "" && attempt.EntryFingerprint != task.Fingerprint` (`starts.go`).

## Rejected

- Guard-reach lens finding 6, which raised the "previous exit was the same" fact alone, is kept as part of F3, not as a finding of its own.
- The repo-invariants lens raised the ratchet finding as class `decision`. It is kept as F9 with class `scope`: a constraint wins over the record's Scope out-list, so the fixer can make the edit without a ruling.

## Focus departures

- "Cards 9, 14, 16: read each test file they delete from or narrow whole. Is every check of each removed test, subtest or row (message, way forward, state and side-effect assertions included) held by the row, flow step or lower-package test the card names?" — cards 9 and 14 were read against their tests (F7, F10, F12). Card 16's narrowed flow files (`beamflow_integration_test.go`, `catchupflow_integration_test.go`, `teardownflow_integration_test.go`, `dobbyflow_integration_test.go`, `createflow_integration_test.go`) were not read whole this round, so its claims are unjudged.
- "Cards 8, 9, 14, 21: can each prescribed flow step be driven through the named harness, seams and rig options with the tier0 tier the card gives it, and can it observe what it says it asserts, including the timing bounds of D9 in card 9?" — card 9's lock steps and timing were checked against `loop_test.go` and `internal/lock` (F10, F11). The harness reach of cards 8, 14 and 21's flow steps was not traced seam by seam.
- "Cards 7, 14, 15, 20: are the Move lists and new rig options complete enough for D2?" — every Move name was checked against a declaration in the tree, and the harness and fake types of dobbyengine were listed (F15). battenshed's per-file fakes beyond card 20's list were not enumerated.
