---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/13-farm-serve-flow.md:4
    summary: "Card 13 runs after card 8 but names `lymnet/farmserve_test#TestRun`, `#pipeDial`, `#awaitHello`, `#caller`, `#options` and `#waitRecorder`; card 8 switches serve_test.go to package farmserve and moves those helpers into rig_test.go, so none of these glyphs exists when card 13 is dispatched."
    fix: "In card 13, replace every `lymnet/farmserve_test#` with `lymnet/farmserve#`, both under **Edit:** (`TestRun`) and **Uses:** (`pipeDial`, `awaitHello`, `caller`, `options`, `waitRecorder`). The gate rejects that rename alone (glyph-not-found, since no card creates the glyphs in package farmserve). So in card 8 also add under **Create:**, after the two rig files: `plan:lymnet/farmserve#TestRun` -> `func TestRun(t *testing.T)`, `plan:lymnet/farmserve#pipeDial` -> `func pipeDial(answers map[string][]answer) func(context.Context, string, string) (net.Conn, error)`, `plan:lymnet/farmserve#awaitHello` -> `func awaitHello(t *testing.T, hellos <-chan farmwire.Hello, done <-chan error) farmwire.Hello`, `plan:lymnet/farmserve#caller` -> `func caller(token []byte, hellos chan<- farmwire.Hello, holds bool) answer`, `plan:lymnet/farmserve#options` -> `func options(t *testing.T, installDir string, pairing io.Reader) Options`, `plan:lymnet/farmserve#waitRecorder` -> `type waitRecorder struct`. Then add a **Uses:** group to card 8 holding `lymnet/farmserve/doc.go`; without it the gate's doc-go-unlisted check refuses the new Create entries. lym loom validate-plan --overlay passes these edits, alone and together with every other fix of this review."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/14-farm-run-session-flow.md:3
    summary: "Card 14's targets cannot give compiling code. It deletes every helper of listenersocket_integration_linux_test.go, including the ones the moved TestRunSession rows still call. It moves waitState only into listenerdial_linux_test.go (package farmserve_test), which package farmserve cannot reach. It folds the generic outcomeOf[T] into the rig's non-generic outcomeOf(t, <-chan leaseEnded). And it never deletes the file itself or targets rig_linux_test.go."
    fix: "Replace card 14's **Edit:** and **Delete:** groups with **Edit:** `lymnet/farmserve#TestRunSession`, `lymnet/farmserve#outcomeOf` and `lymnet/farmserve_test#TestServerDialsTheNextCandidateAndFollowsAMovedListener`, and **Delete:** `lymnet/farmserve/listenersocket_integration_linux_test.go` alone; lym loom validate-plan --overlay passes this shape. Rewrite the Intent to match. (1) Move into rig_linux_test.go (package farmserve) the helpers the rows call, with their names: startedFarm, startFarm, lose, grantedLease, ranLease, runLease, resultsOutput with its two methods, runResultsLease, holds, requireRefusal, waitForRelease and awaitFile, plus `askLease = farmkit.AskLease` and `waitState = farmkit.WaitState`. emptyTree folds into the rig's noTree; eventually folds into waitUntil. (2) Make the rig's outcomeOf generic, `func outcomeOf[T any](t *testing.T, returned <-chan T) T`, keeping its sessionDeadline wait. The existing run-session callers then infer T as leaseEnded unchanged. Do not give it a re-sign arrow: with one, the gate's caller-uncovered check refuses the card over runsession_integration_linux_test.go:666. (3) TestServerDialsTheNextCandidateAndFollowsAMovedListener calls farmkit.WaitState directly, replacing its three waitState calls, since its file stays in farmserve_test. Unverified: that sessionDeadline is long enough for the socket rows, which waited on farmkit.OutcomeOf's own deadline before."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/11-farm-root-rules.md:37
    summary: "Card 11's weighRoot returns only (admission, due), so scheduler.weigh cannot clear s.trimmed where it does today (every weigh past the drain and trimming checks, scheduler.go:465-466). Clearing it only when due leaves trimmed set after a weigh with no pressure; clearing it always clears it on a draining or trimming scheduler. Either way behaviour changes."
    fix: "In card 11's Intent, the weighFacts/weighRoot bullet and the scheduler.weigh bullet: weighRoot also reports whether the after-trim mark was consumed, i.e. it passed the drain and trimming checks. scheduler.weigh clears s.trimmed exactly when that report is true, and reads s.root.freeMB() only when the due report is true. Add rows for both reports to the weighRoot table F6 asks for."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/25-orchcli-beam-flows.md:8
    summary: "Card 25 deletes TestOrchIntegration_Refusals, TestReconcileNotifierFor and TestNotifyHalt_CarriesTheRunsAutonomy as members, and none of their files is deleted. That leaves reconcilenotifier_integration_test.go empty and notifyhalt_integration_test.go empty (card 22 moved writeBeamAutonomy out), and refusal_integration_test.go holding only refusalCase (line 107), which the refusal rows moving into TestOrchInBeam need and no card moves to the rig."
    fix: "In card 25's **Delete:** group, replace the three member glyphs with the files `internal/orchcli/refusal_integration_test.go`, `internal/orchcli/reconcilenotifier_integration_test.go` and `internal/orchcli/notifyhalt_integration_test.go`; keep `internal/orchcli#TestCreelNoticeTags` (its file, pushnotifier_integration_test.go, keeps TestInstallPushNotifier). In card 22's **Edit:** group, add `internal/orchcli#refusalCase`, and in its Intent move refusalCase into rig_integration_test.go beside the daemons. lym loom validate-plan --overlay passes both edits."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/16-farm-cut.md:4
    summary: "Card 16 targets only `lymnet/farmserve#`, yet it trims the probe integration tests of package farmserve_test (TestStartProbes, TestProbeSelfCheckThatFailsExitsFive, TestProbeReadersMatchThisHostsTables). Card 34 likewise targets only `internal/beamcli#`, while beamcli_test holds TestStatus_PrintsThePrimesDobbyAndEachLocalBeams and TestDobby_ReexecsOntoAReplacedBinary. Both ImpactSummaries say the cards cut both package sides."
    fix: "Add the external tests each card may cut as member glyphs; the unit glyphs `lymnet/farmserve_test#` and `internal/beamcli_test#` are refused by the gate's path-missing check. Card 16 **Edit:** add `lymnet/farmserve_test#TestStartProbes`, `lymnet/farmserve_test#TestProbeSelfCheckThatFailsExitsFive` and `lymnet/farmserve_test#TestProbeReadersMatchThisHostsTables`. Card 34 (_lym/plan/34-beam-cut.md) **Edit:** add `internal/beamcli_test#TestStatus_PrintsThePrimesDobbyAndEachLocalBeams` and `internal/beamcli_test#TestDobby_ReexecsOntoAReplacedBinary`. Each Intent states that no other external-side test is cut. lym loom validate-plan --overlay passes both edits. When the card's D5 judgement also reaches other external tests (card 16: modes_test.go, launch_test.go, units_test.go, peerservice_test.go, sshd), each is listed the same way."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/11-farm-root-rules.md:40
    summary: "D2's acceptance criterion asks for each moved function to have a tier0 table whose rows build the package's own fact struct, but card 11 gives weighRoot no rows: its weighFacts cases stay only in TestScheduler's subtests through scheduler.weigh over fakeRoot."
    fix: "In card 11, give TestScheduler a weighFacts subtable beside the pressureFacts and busyFacts ones, with literal expectations: a draining scheduler (drain refusal), a trimming one (its hold), an unreadable measurement (the noRootRefusal prefix), no pressure (a grant), pressure on a first pass (the `trim:` hold), and pressure after a trim (check due), with the consumed-mark report of F3 on each row. Keep the claim that it adds under 0.1 seconds."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/14-farm-run-session-flow.md:42
    summary: "Card 14 says every subtest of TestSocketWithAFarm becomes a row or merges into one, but its row list leaves out AnEndedContextCancelsAQueuedLease (listenersocket_integration_linux_test.go:318), so that case has no named destination."
    fix: "In card 14's Intent bullet listing TestSocketWithAFarm's rows, add the row: an ended context cancels a queued lease, with its assertions kept."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/07-drift-cut.md:43
    summary: "D1 sets an aggregate goal (fewer test lines, and no more top-level tests, per package). The overview's Aggregate goal bullet gives only top-level test counts added. No card carries a line budget: each cut card only says its package ends with fewer test lines than before, with no figure for the lines the rigs, tables and flows add or the lines its deletions must reach."
    fix: "Measurable bar: per package, test lines below the overview's before figure (cmd/lym 11782 at most, driftengine under 11144, farmserve under 10334, orchengine under 8102, orchcli under 7502, beamcli under 8027) and top-level tests at or under the before count. In each cut card (1, 7, 16, 21, 26, 34), add a line budget to the Intent: the estimated lines its package's rig, rule-table and flow cards add, the lines its deletions remove, and the kept tests by name. Do the same in the overview's Shared Decisions Aggregate goal bullet where the gate admits an edit there; the overview outside its Card Index may be frozen. Unverified: the per-card line estimates, which need each card's deletions read; no candidate set was measured in this round."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/03-drift-step-rules.md:30
    summary: "Card 3 changes nextFreeBackup to read its parent with os.ReadDir, a read it does not make today (capture.go:264-275), against the overview's Shared Decision that a moved rule's caller reads nothing it did not read before. Its fallback for a failed ReadDir keeps the old Lstat loop, so the numbering rule lives in two copies and TestStepRules covers one."
    fix: "In card 3's Intent, nextFreeBackup keeps today's per-candidate os.Lstat probes of `<base>.<n>` and its metaDirFor name, any error other than not-exist counting as taken. It fills backupFacts with the names it has found taken and asks backupNumber after each probe, stopping when backupNumber returns the n just probed. Drop the ReadDir read and its fallback. The backupNumber table rows stay as listed."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/05-drift-producer-flows.md:20
    summary: "Card 5's account of the producer tests does not match the code. TestDriftBaseline holds no 'first baseline sealed and committed' or 'baseline over an existing capture' case: its rows are scope, lock, record-state and halt cases (baseline_test.go). TestJudgementGate's rows are a valid file, a missing file and another spawn id, not a malformed entry. All four tests are already tables over the fixtures card 2 moves into the rig, so the card changes nothing it names."
    fix: "Rewrite card 5's four bullets to name each test's current rows and the one change the card makes to each: which rows merge, what new outcome assertion a row gains, or that the test is already the producer's flow. When no test changes, remove the card with lym loom remove-card and name the four tests in card 7's kept list as the producer flows D4 asks for."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/08-farm-rig.md:78
    summary: "Card 8 says rig_linux_test.go takes the run-lease helpers other _linux files use, but leaves sessionDeadline, the const that entry, handoff and provision integration files read (runsession_integration_linux_test.go:31), in runsession_integration_linux_test.go. It also moves plentiful, atOnce, checkGone, connectedServer, leaseEnded and outcomeOf, which only TestRunSession's file uses."
    fix: "In card 8's **Edit:** group add `lymnet/farmserve#sessionDeadline` (lym loom validate-plan --overlay passes it), and in the Intent move it into rig_linux_test.go. Correct the bullet's claim to say the rig also takes the run-session helpers it lists for the socket rows card 14 moves in."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/01-cmd-wiring-table.md:32
    summary: "The overview's Kept by citation (D5) bullet names only farmserve's eleven, TestContract_TheRealSystemctlAnswersAsRecorded, TestOverviewAutonomyTable_MatchesTheRenderer and the //lym:guard tests. cmd/lym also holds tests pattern/ backgrounds cite that are not //lym:guard tests: TestBrowserServer_OnlyTheHubViewStartsOne (PATTERN-hub-view, //lym:only), TestFarmLanguageFacts_MatchTheShippedTable and the stand-in contract tests TestFarmJobs_TheStandInAnswersAsTheGateDoes, TestHubFacts_TheStandInAnswersAsTheReaderDoes and TestMachineMail_TheStandInAnswersAsTheCarrierDoes."
    fix: "In card 1's Intent step 1, name these five cmd/lym tests as kept by citation under D5 (the stand-in contract tests also under D6), whatever the redundancy list says. Add them to the overview's Kept by citation bullet where the gate admits an edit there."
---

### [BLOCKING] Card 13's refs name a package side card 8 removes

**Location:** `_lym/plan/13-farm-serve-flow.md:4`

**Issue:** Card 8 switches `lymnet/farmserve/serve_test.go` from `package farmserve_test` (line 4) to `farmserve`, and moves `pipeDial`, `awaitHello`, `caller`, `options` and `waitRecorder` into `rig_test.go`.
Card 13 lists card 8 under **After:**, yet still edits `lymnet/farmserve_test#TestRun` and uses the five helpers under `farmserve_test#`.
When card 13 is dispatched, those glyphs no longer exist.
Renaming the glyphs alone fails the gate's glyph-not-found check, because no card creates them in package `farmserve`.
The fix pairs the rename with `plan:` Create entries on card 8, and the plan gate passes the pair.

### [BLOCKING] Card 14's targets delete the helpers its moved rows need

**Location:** `_lym/plan/14-farm-run-session-flow.md:3`

**Issue:** The subtests of `TestSocketWithAFarm` call the file's helpers at `listenersocket_integration_linux_test.go:30-167`: `startFarm`, `lose`, `grantedLease`, `runLease`, `runResultsLease`, `holds`, `requireRefusal`, `waitForRelease`, `askLease` and `waitState`.
Card 14's **Delete:** group removes every one of them, while its Intent says the helpers the rows need move into `rig_linux_test.go`; no target covers that file.
The file's `outcomeOf[T any]` (line 36) is called on `askLease` outcomes and `ranLease` channels.
The rig's `outcomeOf` (`runsession_integration_linux_test.go:622`) takes only `<-chan leaseEnded`, and card 8 moves it unchanged, so the rows would not compile once they sit in package `farmserve`.
`waitState` goes only to `listenerdial_linux_test.go`, a `farmserve_test` file that package `farmserve` cannot see.
The card deletes the file's members but never the file.

### [MEDIUM] Card 11 loses where `s.trimmed` is cleared

**Location:** `_lym/plan/11-farm-root-rules.md:37`

**Issue:** Today `scheduler.weigh` clears `s.trimmed` on every pass that gets past the drain and trimming checks (`scheduler.go:458-466`), whatever the measurement says.
Card 11 moves those checks into `weighRoot`, which returns only an admission and whether the free-space check is due.
Its text has the caller clear `s.trimmed` and read `freeMB` only when the check is due.
That leaves the mark set after a weigh with no pressure, so the next pressured weigh skips the `trim:` first pass.

### [MEDIUM] Card 25 leaves two files empty and one helper with no home

**Location:** `_lym/plan/25-orchcli-beam-flows.md:8`

**Issue:** `refusal_integration_test.go` holds `TestOrchIntegration_Refusals` (line 28) and `refusalCase` (line 107).
`reconcilenotifier_integration_test.go` holds only `TestReconcileNotifierFor` (line 20).
`notifyhalt_integration_test.go` holds `writeBeamAutonomy` (line 31, which card 22 moves) and `TestNotifyHalt_CarriesTheRunsAutonomy` (line 46).
Card 25 deletes the three tests as members, so two files are left empty.
`refusalCase`, which the refusal rows moving into `TestOrchInBeam` still need, stays in a file with no test.

### [MEDIUM] Cards 16 and 34 leave out the external test package they cut

**Location:** `_lym/plan/16-farm-cut.md:4`

**Issue:** `lymnet/farmserve` has seventeen `farmserve_test` files, among them `probe_integration_linux_test.go`, whose probe integration tests card 16's step 4 trims.
`internal/beamcli` has seven `beamcli_test` files; the three that cards 30 to 33 leave (`dobbyreexec_integration_test.go`, `dobbyreexec_unix_integration_test.go` and `status_integration_test.go`) stay in card 34's reach.
The plan format treats `<dir>` and `<dir>_test` as separate units, so the cards' `lymnet/farmserve#` and `internal/beamcli#` targets do not cover those files.
The bare `_test#` unit glyphs fail the gate's path-missing check, so the fix lists member glyphs.

### [MEDIUM] Card 11's weighRoot has no table rows

**Location:** `_lym/plan/11-farm-root-rules.md:40`

**Issue:** D2 and its acceptance criterion give each moved function a `tier0` table whose rows build the package's own fact struct.
Card 11 creates `weighFacts` and `weighRoot`, then leaves their cases to `TestScheduler`'s subtests through `scheduler.weigh` and `fakeRoot`, so no row builds a `weighFacts`.

### [MEDIUM] Card 14 drops one socket subtest without a destination

**Location:** `_lym/plan/14-farm-run-session-flow.md:42`

**Issue:** `TestSocketWithAFarm` has twelve subtests (`listenersocket_integration_linux_test.go:176-398`).
Card 14's row list covers eleven and leaves out `AnEndedContextCancelsAQueuedLease` (line 318), yet the card says every subtest becomes a row or merges into one.

### [MEDIUM] No card carries a line budget for D1's aggregate goal

**Location:** `_lym/plan/07-drift-cut.md:43`

**Issue:** The rubric's aggregate-goal rule asks the overview to say how the cards reach the goal: the cards that cut, each one's line budget, and the tests kept.
The overview's Aggregate goal bullet counts top-level tests added and deleted, but states no line figure.
Each cut card repeats the goal (fewer test lines than the before figure) without a budget.
So nothing in the plan shows the goal is reachable once the rigs, rule tables and flows add their lines, notably for `lymnet/farmserve`, `internal/orchcli` and `cmd/lym`.

### [MEDIUM] Card 3 adds a read and keeps a second copy of the numbering rule

**Location:** `_lym/plan/03-drift-step-rules.md:30`

**Issue:** `nextFreeBackup` today probes each `<base>.<n>` and its metadata name with `os.Lstat` (`capture.go:264-275`).
Card 3 replaces this with one `os.ReadDir` of the parent, which the overview's "No change of behaviour" decision rules out, since the caller would now make a read it did not make before.
It keeps the Lstat loop as a fallback for a failed ReadDir.
That leaves a second copy of the rule outside `backupNumber`, on a path no row of `TestStepRules` reaches.

### [LOW] Card 5 describes producer cases the tests do not hold

**Location:** `_lym/plan/05-drift-producer-flows.md:20`

**Issue:** `TestDriftBaseline`'s rows (scope off, an unset scope, a held lock left running, a moved HEAD, a failed fallback and others) hold no sealed first baseline and no baseline over an existing capture.
`TestJudgementGate`'s rows are `ValidFile`, `MissingFile` and `AnotherSpawnID`.
The four tests are already tables over the fixtures card 2 moves, and their rows stay as they assert today, so the card states no change it makes.

### [LOW] Card 8 leaves a shared const out of the `_linux` rig

**Location:** `_lym/plan/08-farm-rig.md:78`

**Issue:** `sessionDeadline` (`runsession_integration_linux_test.go:31`) is read by the entry, handoff and provision integration files, yet card 8 does not move it.
Meanwhile it moves helpers that only `TestRunSession`'s file uses, against its own claim about which helpers the rig takes.

### [LOW] The citation keep list leaves out five cited cmd/lym tests

**Location:** `_lym/plan/01-cmd-wiring-table.md:32`

**Issue:** A scan of `pattern/` for test names of the six packages finds these `cmd/lym` tests cited outside the `//lym:guard` set:
`TestBrowserServer_OnlyTheHubViewStartsOne` (`pattern/PATTERN-hub-view.md`), `TestFarmLanguageFacts_MatchTheShippedTable`, `TestFarmJobs_TheStandInAnswersAsTheGateDoes`, `TestHubFacts_TheStandInAnswersAsTheReaderDoes` and `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` (`pattern/PATTERN-network-module.md`, `pattern/PATTERN-test-stand-ins.md`).
The overview's list of tests kept by citation, and card 1's kept set, name none of them.
Card 1 deletes none of them, so the risk is only the redundancy run's list being read against an incomplete keep list.

## Rejected

- Guard-reach's LOW finding on card 3's ReadDir fallback is merged into F9, which carries it with the overview contradiction.
- Affected-set F1 and repo-invariants F2 and F3 describe one defect of card 14's targets and are merged into F2.
- Card 9 widening `TestACallerOfAnotherBuildIsGrantedNoRun`, a cited test, with every `judgeReport` branch was weighed and dropped: D2 puts a moved rule's rows in the test that already tests it, and the branches are the release judgement that test is cited for.
- The prescribed redundancy command (cards 1, 2, 17, 22, 27) is not raised as a run-limit breach: it names one package and tags `tier0,tier1`, it runs under `withGateSlot` (`cmd/testtiming/redundancy.go:238`), and the decision record's parent entry prescribes it. None of the rubric's run limits names it.

## Focus departures

- "Run limits and commands the cards prescribe: the go run ./cmd/testtiming -redundancy call of cards 1, 2, 17, 22 and 27 (what tiers and processes it starts and whether a run session is admitted to run it)…": I read what the command starts (`go test -tags tier0,tier1 -json -count=1` and coverage runs under a gate slot, with `prebuildLym`). I did not establish whether this session's shell guard admits `go run ./cmd/testtiming`, since running it would start the measurement. That question is left open, not settled.
- "Flow cards 4, 5, 6, 13, 19, 20, 24 and 25: read the existing tests each one names…": I read the subtests of cards 4, 5, 6 and 14's tests, and card 13's against card 8. I did not read the orchengine tests cards 19 and 20 fold or the orchcli start tests card 24 folds, case by case, so their row lists were not checked against the code.
