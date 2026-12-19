# Lens review — test-cut-cli-misc plan

Every lens fork returned a report: coverage, row-validity, forced-edits, guard-reach and way-forward.
Duplicates are merged and listed once, with every lens that raised them.

## Findings

- **guard-reach 1, way-forward 1, row-validity 10, coverage 8 — MEDIUM — card 3 backup numbering on a parent that cannot be listed — fixed differently.**
  The proposals were to pass per-candidate exists answers into `backupFacts`, or to return the `ReadDir` error. I did not make either change. The first leaves no rule for the function to hold, and the second turns today's success into a refusal.
  Instead, `nextFreeBackup` keeps today's per-candidate `os.Lstat` probe when the parent's `os.ReadDir` fails, so the backup chosen is today's in every state. The false sentence about the rename failing is gone.
- **guard-reach 2 — LOW — card 9 reads the update record for a draining farm — fixed as proposed.**
  `updater.begin` now fills the drain fact first and reads the record only when the farm does not drain.
- **way-forward 2 — LOW — card 1 names no step after a refused redundancy run — fixed as proposed.**
  Added the fallback line: name the failure, then fold by D6 and D5's criteria alone.
- **way-forward 3 — LOW — card 34 step 7's gate call lacks `--wait` — fixed as proposed.**
  The call now carries `--wait`, as the before call in the overview did.
- **forced-edits BLOCKING 1 — card 8, `serve_test.go` reads `dpkgRecording` from external `provision_test.go` — fixed as proposed.**
  `dpkgRecording` moves into `rig_test.go`, and `provision_test.go` switches to package `farmserve`. A grep found that the file uses no other external helper, and no name of its declarations collides in `farmserve`. Card 8 lists its five tests and the const.
- **forced-edits BLOCKING 2 — card 14, `listenerdial_linux_test.go` calls external `farmExit` — fixed differently.**
  The proposal was to move `farmExit` and switch `probe_integration_linux_test.go`, which would start a chain of package switches. I did not make it.
  Instead, `listenerdial_linux_test.go` stays in `farmserve_test`, and `waitState` moves into it, since it is that helper's last user once the listener-socket file goes. Card 14 now lists `lymnet/farmserve_test#waitState` in place of the unchanged test.
- **forced-edits LOW 1 — card 8 claims `options` is used outside `serve_test.go` — disputed, premise false.**
  Card 8's Intent names `pairingJSON` and `tokenOne` as the outside users, in the `ramroot_integration_linux_test.go` bullet. It makes no claim about `options`.
- **forced-edits LOW 2 — card 2's helper list is partial — fixed as proposed.**
  Added `judgeFixture`, `recordTestAsk`, `withKey`, `withKeys`, `templateConfig` and `expectationBaseline`. The glyphs come from `lym quarry glyphs --text internal/driftengine`.
- **forced-edits LOW 3 — cards 26 and 34, `cmd/lym#testOnlyCodeAllowed` reasons may go stale — fixed differently.**
  The proposal was to recheck the reasons and edit them on a miss. I did not make it, because it would put an edit target on a card that may change nothing.
  Instead, each card states as its obligation that the cut keeps a caller. Card 26 keeps `TestUnderOwnHold`'s wiring row with its `WriteHold` call. Card 34 keeps a beamcli caller of each of `WriteHold` and `WriteSetup`. The reasons then stay true.
- **forced-edits LOW 4 — card 21, the keep reason at `internal/orchengine/prompt_test.go:213` names a test card 21 trims — fixed as proposed.**
  Card 21 now names that line and rewrites the reason.
- **row-validity 1 — MEDIUM — card 6, `TestCaptureCurrent`'s cases cannot be `RunCapture` rows — fixed as proposed.**
  Its rows carry an entry field naming `CaptureCurrent`, and the held-lock wait moves to such a row. The wrong "held briefly" capture row is gone.
- **row-validity 2 — MEDIUM — card 3's new `TestCheckDirs` rows only re-check `gateslot` — fixed as proposed.**
  The rows, the `TestCheckDirs` Edit target and the `seedDriftConfig` Uses entry are dropped. Card 6 sends the dir cases away as a lower package's answer and keeps one wiring row each.
- **row-validity 3 — MEDIUM — card 10 folds the version, language and distribution rows — fixed as proposed.**
  They stay connection rows, since `openToolchainStream` decides them.
- **row-validity 4 — MEDIUM — card 11 folds two scheduler subtests on a false premise and duplicates `weigh`'s branches — fixed as proposed.**
  The two subtests stay. The new rows are limited to `floorPressure`, `cachePressure` and the busy way forward per mode. The existing subtests reach `weighRoot` through `weigh`.
- **row-validity 5 — LOW — card 23's `noticeForHub` rows repeat card 25's flow case — disputed, every fix worse.**
  The D2 acceptance criterion requires each moved family to end with a `tier0` table whose rows hold its cases (decision record, Acceptance criteria, D2). Dropping the rows leaves the moved notifier choice with no `tier0` table. A `tier0` row is also the cheaper holder of the case.
- **row-validity 6 — LOW — card 24's refusal row needs `startHarness.runWith` — fixed as proposed.**
  Added it to Uses, and the row now runs through `runWith` with `readBeamFacts` stubbed.
- **row-validity 7 — LOW — card 13's new `TestServeFlow` repeats `TestRun`, and its mechanics and Uses are off — fixed as proposed.**
  Card 13 now widens `lymnet/farmserve_test#TestRun` into the flow, with `pipeDial`, `awaitHello`, `caller`, `options` and `waitRecorder` in Uses and no "fixed clock". Card 16 keeps `TestRun`, and the overview's count drops the added test.
- **row-validity 8 — LOW — card 20's usage-limit row uses the wrong helper — fixed as proposed.**
  Uses now names `internal/orchengine#restartEnv.stopOnLimit`.
- **row-validity 9 — LOW — card 5 labels `TestJudgementGate` the judge producer's flow — disputed, premise false.**
  `internal/driftengine/judge.go:1-2` reads "judge.go holds the judge's seat table and the request Drift-Verify hands it; the `judgement` gate entry checks what the judge writes". So `judge_test.go`'s `TestJudgementGate` is the judge producer's existing test, and Drift-Verify is the row that hands it work.
- **coverage 1 — MEDIUM — D2 families the plan declines to move — fixed differently.**
  The proposal was to move each family or ask the parent. Some declined families already meet the D2 criterion, and the plan now says so:
  - `missingDirRefusal` is tabled in `TestStepRules`.
  - `refuseNonPrime` and `beamUpRefusal` are tabled by `TestRefuseNonPrime` and `TestBeamUpRefusal`.
  - `runsWindowTitleOf` is tabled by `TestRunsWindowTitleOf`.
  - `orchCLI.orchSpec`, at `internal/orchcli/start.go:213-235`, builds the spec from the config alone and has `tier0` tests.
  - `StampAutonomy` now gets `tier0` rows in card 23.

  Three remaining families are a lower package's answer, which D5 deletes as re-checks: drift's dir resolution (`gateslot.ResolveCommandDir`), the parent orch strand (`orchroute.FromPair`, `internal/orchcli/notify.go:266-269`) and beamcli's root-hold reading (`boardengine` `Effective`).
  For those three the parent recorded the narrowing, under "D2 moves no function for the configured-dir, parent-orch and root-hold families". The overview's "Reading of D2" bullet cites that record.
- **coverage 2 — MEDIUM — tests are deleted before the before-cut report runs — fixed as proposed.**
  The report run is now the first step of each package's first card: card 1, and the rig cards 2, 17, 22 and 27. Each cut card works from that report, and its change list names the tests the flow cards deleted. The overview's deletion bullet says so.
- **coverage 3 — MEDIUM — card 6 drops the empty-baseline metadata clear, a branch that removes records — fixed as proposed.**
  That row is kept in `TestRunCapture`.
- **coverage 4 — MEDIUM — card 15 may drop the another-account refusal `pattern/PATTERN-peer-join.md` credits — fixed as proposed.**
  The case is kept.
- **coverage 5 — LOW — cards 9 and 23 add new tables where `tier0` tests already test the rule — fixed as proposed.**
  Card 9's rows now join `TestBeginRefusesWhileTheFarmDrains`, `TestACallerOfAnotherBuildIsGrantedNoRun` and `TestBeginProvisionRefusesWhatItCannotMeet`. `TestUpdateChoice` and its file are dropped, and card 16 keeps the first of those tests.
  Card 23's remote-control rows join `TestStart_LaunchPassesAndMarksRemoteControl`.
- **coverage 6 — LOW — card 25 places no home for `TestOrchIntegration_Refusals`'s permission-mode step — fixed as proposed.**
  It becomes a row of `TestOrchInBeam`.
- **coverage 7 — LOW — the overview and card 34 contradict D7 on `internal/orchengine` — fixed as proposed.**
  Both now state it as having no `tier1` cost and note that its row reads zero.
