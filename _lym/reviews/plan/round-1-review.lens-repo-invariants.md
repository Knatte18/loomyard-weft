```yaml
lens: repo-invariants
outcome: reported
```

Lens repo-invariants: for each card, check the test seams, the doc text and the card order against repository invariants that no card lists.

**Per card: invariants checked**
- **Card 1:**
  - Tier per file: held. The row joins the existing tier1 `shedengine_test` file.
  - Doc text: held. No `doc.go` describes this.
  - Card order: held. It passes on today's code.
- **Card 2:**
  - Reflective seam test: held, none applies.
  - Doc text: held. `stencilhistory.go`'s comment goes with the file, the `fabricengine/doc.go` paragraph is listed, and `PATTERN-stencil-ownership` stays true.
  - Tier per file: at risk. The `TestMain` file split is unstated (LOW finding).
  - Card order: held.
- **Card 3:**
  - Reflective seam test over `RunRecordPaths` or `StatusCodec`: held. None exists; `TestInstallRequiredSeams` checks no field set by reflection.
  - Doc text: held. `doc.go`'s `# Required seams` section is listed.
  - The "never a nil function" claim for partial installs: broken for `StatusFile` once card 5 lands (MEDIUM finding).
- **Card 4:**
  - Tier per file: held.
  - Doc text: held. The `fabriccore/doc.go` paragraph is listed.
  - Card order: held. The card 1 and card 3 inputs exist before it.
- **Card 5:**
  - Deleted symbols' other users: held. `landingRunDone` is listed; the same-named constants in `battenshed`, `pairteardown` and `loomcli` are separate.
  - Signature change: held. The three callers named exist, and `readOriginEnded` is the real name.
  - Doc text: held. `fabricengine/doc.go:327` is listed.
  - `PATTERN-shed-driver`'s rule that no package joins `SelfRunID` itself: held. `SelfRunID` is handed to the `StatusFile` constructor.
- **Card 6:**
  - Card order and compile: broken. Dropping the `boardengine` import from `replay_integration_test.go` takes away board helpers that other fabric test files still call (BLOCKING finding).
  - The moved test can't reach fabric test-package helpers from `boardengine` (MEDIUM finding).
  - Doc text: held.
- **Card 7:**
  - Card order: held. Dropping `boardkit` from `pull_integration_test.go` leaves no dangling symbol.
- **Card 8:**
  - Card order: held only after card 6. It depends on card 6's `TestBoltReplayByEntry`, which comes earlier.
  - It also uses the board helpers that card 6 removes (covered by the card 6 BLOCKING finding).
- **Card 9:**
  - Test-only code: held. `FastForwardPairSnapshotForTest` sits in `export_test.go`.
  - Tier per file: held.
- **Card 10:**
  - All held.
- **Card 11:**
  - All held. Reflective tests exist only for merge vocabulary, unwire and merge state.

**Findings**

1. **BLOCKING · consistency** · `_lym/plan/06-replay-classification.md` (the line where `newRecordsFixture` drops `boardkit.InstallReplay` and the file drops `internal/boardengine`)
   - Summary: once `replay_integration_test.go` drops its `internal/boardengine` import, the helpers built on `boardengine.Task` can't stay in that file. Those are `boardEntry`, `boardFileOf`, `withBoardTitle`, `withBoardStatus` and `boardTitles`. Other files of the same test package still call them, so the package stops compiling and card 6 can't pass its own gate.
   - The callers left behind:
     - `pushclasses_integration_test.go:202`, which no card touches.
     - `boltpullfirst_integration_test.go:451-464`, which only card 8 edits, later.
     - `boltreplayers_integration_test.go:139`.
   - Evidence: `internal/fabricengine/replay_integration_test.go:161-215`, `internal/fabricengine/pushclasses_integration_test.go:202`, `internal/fabricengine/boltpullfirst_integration_test.go:451`.

2. **MEDIUM · consistency** · `_lym/plan/06-replay-classification.md` (the `TestOneRepositorySecondMachine_AdoptPullAndReplay` bullet)
   - Summary: the test moves whole to `internal/boardengine`'s external tests, but its body calls helpers that live only in `internal/fabricengine`'s test package. The card plans no way to rebuild them there, so the moved test can't compile in `boardengine` as written.
   - The helpers: `oneRepoPushRecords`, `oneRepoPairFabric`, `oneRepoRecordsTip`, `oneRepoBoardSlugs`, `refLines`, `namespaceHeadsPrefix`, `namespaceBoardRef`, `namespaceTagsPrefix`, `boardFileOf`, `boardEntry` and `statusJSON`.
   - Evidence: `internal/fabricengine/onerepository_lifecycle_integration_test.go:34,111-176,410-695`; `clone_singlerepo_integration_test.go:32-37`; `replay_integration_test.go:161-222`.

3. **MEDIUM · consistency** · `_lym/plan/03-run-record-seams.md` (the partial-installs sentence about `newTakeoverFixture`)
   - Summary: card 3 promises the partial test installs leave no nil function for the replays cards 5 and 6 route through the seams. But `newTakeoverFixture` installs `RunRecordPaths` with only `TreeStatusRel`, and card 3 adds only `RunsRootRel`, `RunDirRel` and `SelfRunID`.
   - Card 5 makes `finalizeEnteredRead` call `RunRecordPaths.StatusFile`, which stays nil there. A replay of an ended run under that fixture would then dereference a nil function. Today's code calls `shedrun.StatusFile` directly, so the fixture is safe now.
   - Evidence: `internal/fabricengine/takeoverrun_integration_test.go:49`; `internal/fabricengine/replay.go:277,305`.

4. **LOW · consistency** · `_lym/plan/02-stencil-source.md` (the Create entry for `stencilsource_test#TestMain`)
   - Summary: `PATTERN-test-speed` requires `TestMain` to sit in a support file that holds no test function and names no tier, and every test file to name one tier. The card creates `TestMain` beside two tier1 tests without saying they go in separate files.
   - Evidence: `pattern/PATTERN-test-speed.md:24,28`.

**Tool calls**
1. Grepped for reflective tests and for `PATTERN.md` and `pattern/` mentions of the moved symbols: the manifest held no scan or pattern text.
2. Read the `PATTERN-shed-driver` run-directory rule, the `fabricengine/doc.go` mentions, and the scans naming stencil files: the manifest lacked the doc and pattern text.
3. Read `TestInstallRequiredSeams` and grepped for files naming the moved files: to check whether a reflective seam test or a scan covers the new fields.
4. Grepped for other users of card 5's and card 6's deleted symbols, the enclosing function at `originreconcilemoves.go:607`, and the owner maps: needed for the card-order and compile checks.
5. Read `PATTERN-test-speed`'s tier-per-file rules and looked for importer allowlists: needed for the tier-tag invariant.
6. Read `PATTERN-test-speed`'s `t.Parallel` rule: to judge the sequential seam tests.
