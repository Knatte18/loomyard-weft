---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:135
    summary: D6 sends TestFileLength_FailuresNameTheFix to a row of a guard self-test that does not exist, or deletes it as a wording pin, though it is the only test of fileLengthFailures' cap and ratchet rules, and D6's marker rule lets an unmarked test fold into a //lym:only guard and leave every task gate
    fix: "In D6's third bullet, replace the failure-message rule with: a guard's failure-message test that asserts Go-filled values over the guard's own decision function stays as that guard's rule table, under its name and with no //lym: marker; `TestFileLength_FailuresNameTheFix` is such a table and stays. A failure-message test goes only when every assertion is static wording. In D6's fourth bullet, make the marker rule two-way: a test folds only into a test carrying exactly the same //lym: and //testtiming: markers, an unmarked test only into an unmarked one, so each case runs under the same gate keys as before. Add to the D6 acceptance criterion: `TestFileLength_FailuresNameTheFix` (or the unmarked table holding its rows) still exists unmarked and passes."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:91
    summary: D4 trims each kept farmserve substrate test to one case of its substrate effect, but pattern/PATTERN-gate-farm.md and pattern/PATTERN-lym-release.md cite several of them for several clauses through the real mode, and cite two more checks with no test name, which D5's keep rule does not reach
    fix: "In D4's `lymnet/farmserve` tier1 paragraph, replace the one-case trim with: a test a `pattern/` background cites keeps one case per clause its citations name, through the real mode — `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` keeps the forced command, the permitlisten ports and the unnamed-key refusal (`pattern/PATTERN-gate-farm.md:60`); `TestOwnUserServerConfinesAPeersRun` keeps the status-directory mask, the subordinate id, the tmpfs over home and PATH alone (gate-farm lines 30-34); `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease` keeps a case per check `pattern/PATTERN-lym-release.md:43-45` names (pin, newer serial, refusal, plugin tree hash) or D8 rewrites that clause to name the D2 table that holds them. An uncited substrate test is trimmed to one case. In D5's Kept list add: a check a `pattern/` background credits to the package's tests without a test name — the start probe's refusal of root (gate-farm line 42) and the namespace tests' install-directory mask and no-capability start (gate-farm line 45) — keeps a test or row through the real mode. In D8 add: a background clause whose check moves into a D2 row is rewritten to name that row's test."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:71
    summary: D3 makes the unix-only lymnet/farmserve/starthost_test.go the rig for helpers that unconstrained tier0 files and _linux tier1 files use, which breaks the non-unix build of the test binary unseen by any gate, and puts tier0 and tier1 helpers in one file against D3's own tier split
    fix: "Rewrite D3's `lymnet/farmserve` bullet: the connect-and-lease helpers that `serve_test.go`, `connection_test.go` and `update_test.go` use (such as `pipeDial`, `callerPair`, `awaited`) go into one new rig support file with no build constraint; the run-lease and polling helpers of the `_linux` integration files go into one new `_linux` support file; `starthost_test.go` keeps only the farm-mode host it holds today. State the bound: a rig file's build constraint is no narrower than that of every file using its helpers. Change the D3 rationale sentence 'so each test file still names one tier' to name the real reason, or drop it, since a support file names no tier (`pattern/PATTERN-test-speed.md:33`)."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:126
    summary: D5 says a folded test's //testtiming:keep marker goes with it, but D6 folds seven keep-marked tests into one table, and two stacked keeps are an error
    fix: "In D5 replace 'its marker goes with it' with: a keep-marked test folds only where the target test's one keep reason can name what each folded test pins; otherwise it stays apart under its name. In D6's fourth bullet name the keep-marked tests of the fold set — `TestRootHookSuppressedUnderTest`, `TestExitCode_HelpPaths`, `TestExitCode_UnknownModule`, `TestExitCode_HandlerFailure`, `TestJSONHelp_Schema`, `TestShortcuts_FileAndRootListing`, `TestPersistentPreRunE_NoInfoOrWarnLoggingAheadOfSeedStencils` — and state that the folded table carries one `//testtiming:keep` line whose reason names what each of them pins."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:151
    summary: D7 takes the report's calls test counts as proof that the tier ran each package, but calls holds per-call totals with no package, and the latest entry D7 reads is stated without an observed result
    fix: "Replace D7's sentence 'Each call's test counts in the report's `calls` show that the tier ran each package.' with: each package's `tier: 1` row in `package_costs` carries a `latest` entry whose `measured` time falls after the measuring call's start, which shows the call ran that package; `internal/orchengine` and `lymnet/farmserve` have no such row. Add the pin: `latest` is `internal/gatecli/report.go`'s `latestCost` (counts, `host`, `measured`), the newest kept record of a package and tier, and a `lym gate report --slug test-cut-cli-misc` at base `ffbdc9460` shows only `tier: 2` baseline rows with no `latest` for these packages until the run's first tier1 call. Change the `Review: D7` criterion to name that `latest.measured` check in place of the `calls` test counts."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:52
    summary: D2's premise fails for internal/orchengine, whose tests are all tier0 and drive Watcher.Tick over in-memory fakes, and for two listed rules that are already pure (driftengine's metaDirFor, orchengine's recordUsageLimit), which D2's own pure-already clause excludes
    fix: "In D2's family list, drop 'the capture meta directory's placement' from the `internal/driftengine` line (`internal/driftengine/paths.go#metaDirFor` is already pure) and drop the usage-limit choice from the `internal/orchengine` line (`internal/orchengine/usagelimit.go#recordUsageLimit` is already pure over State); their tests only fold. For the rest of the `internal/orchengine` families, either drop them so orchengine only folds (its tests reach the rules at tier0 through `watchEnv` fakes, not a hub, process, git or loop), or widen D2's heading criterion with the reason those rules move anyway, such as a rule reached only through a Tick that also sends creel steps and saves state, and state it as a bound. Update the D2 acceptance criterion to match the list."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:204
    summary: The test-growth-guard open risk says the peer's count is not yet defined and leaves its effect to be found out, but the peer's code defines it, counting top-level tests plus t.Run call sites so a table loop counts once however many rows it holds
    fix: "Delete the `test-growth-guard` bullet under Open risks. Add under Constraints: `test-growth-guard`'s count baseline counts per package the top-level test functions and the `t.Run` call sites a static scan finds, so a table-driven loop counts once however many rows it holds (`internal/testreach/testcounts.go` `TestCounts` doc in the `test-growth-guard` worktree, read 2026-12-19); folding narrow tests into rows lowers it, and a D2 table that adds a top-level test or a `t.Run` site counts one each."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:137
    summary: D6 folds TestCLITree_EveryCommand, which calls t.Chdir and so cannot run in a parallel test, into one table with parallel wiring tests, in an unnamed file, though pattern/PATTERN-cli-cobra.md cites cmd/lym/clitree_test.go by path for that walk, and D8 covers only cited test, helper or fixture names, not test-file paths
    fix: "In D6's fourth bullet, take `TestCLITree_EveryCommand` out of the wiring fold: it stays a serial test in `cmd/lym/clitree_test.go`, which `pattern/PATTERN-cli-cobra.md:27-30` cites by path. In D8's first bullet, widen the rule to a comment, `doc.go` paragraph or `pattern/*.md` background that names a test, a test file, a helper or a fixture the cut removes, moves or merges; and widen the `Review: D8` criterion the same way."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:207
    summary: The internal/driftcli line asks the parent whether to file a test-cut note, a step the run may take itself, since a follow-up goes on the board as a note within the run's limits
    fix: "Delete the `For the parent: should a test-cut note be filed for internal/driftcli...` bullet under Open risks, and drop Q6 from the support log's Question ledger as open. Settle it in the record instead: add a line to `## Notes for the plan writer` saying the run files a board note in the `test-cut` project for `internal/driftcli`, whose integration tests repeat the engine's cases; or drop the note if it is not wanted."
---

### [BLOCKING] D6 removes the file-length ratchet rule's only test from the task gates

**Location:** `_lym/discussion/decision-record.md:135`

**Issue:** `cmd/lym/filelength_test.go:102-120` holds the guard `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, marked `//lym:guard` and `//lym:only darn-guards finalize`.
`cmd/lym/filelength_test.go:122-150` holds `TestFileLength_FailuresNameTheFix`, unmarked, the only table over `fileLengthFailures`: unlisted at and past the cap, grown, shrunk past or within the cap, and gone.
No separate self-test exists for it to become a row of.
Folded into the guard, it inherits `//lym:only` and runs only at `darn-guards` and `finalize`.
D6's marker rule bars only a marked test folding into a test with other markers, so nothing stops this.
Read as a wording pin, it is deleted and the ratchet rules lose their test.
Either way D6's bound, that no guard loses a check, breaks for `PATTERN-file-length`, a tested constraint.
All four lenses raised this.

### [BLOCKING] D4's one-case trim breaks the farm checks the backgrounds credit to cited tests

**Location:** `_lym/discussion/decision-record.md:91`

**Issue:** `pattern/PATTERN-gate-farm.md:60` cites `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` for three effects of a real sshd, and the test drives several logins (`lymnet/farmserve/sshd_integration_linux_test.go:130`, `:194`, `:200`).
Lines 30-34 cite `TestOwnUserServerConfinesAPeersRun` for the status-directory mask, the subordinate id, the tmpfs over home and `PATH` alone.
`pattern/PATTERN-lym-release.md:43-45` cites `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease`, whose six rows drive the real updater (`lymnet/farmserve/sharedrelease_integration_linux_test.go:31-73`).
D4 keeps one case of each and moves the decision cases into D2's pure rows.
D5 keeps the names, so the backgrounds go on crediting the tests with checks they no longer make, and D8 fixes only removed names.
A pure row cannot hold that a real sshd forces the command.
Gate-farm lines 42 and 45 credit the root refusal and the namespace tests' mask and no-capability start to the package's tests without a test name, which D5's keep rule does not reach.
`PATTERN-gate-farm` is a tested constraint, so its confinement checks are guard cases.

### [MEDIUM] D3's farmserve rig file is unix-only and mixes tiers

**Location:** `_lym/discussion/decision-record.md:71`

**Issue:** `lymnet/farmserve/starthost_test.go:1` is `//go:build unix`, and `starthost_other_test.go` holds only a `serveFarmMode` stub.
`serve_test.go`, `connection_test.go` and `update_test.go` have no build constraint, and they declare the helpers D3 moves (`serve_test.go:69`, `connection_test.go:76`, `update_test.go:34`).
After the move their test binary no longer builds off unix.
`cmd/lym/crosscompile_test.go:66` builds only `GOOS=linux`, and builds no tests, so no gate sees it.
The same file would also take the `_linux` tier1 helpers, against D3's rule that tier0 and tier1 rigs are separate files.

### [MEDIUM] D5's keep-marker carry conflicts with D6's wiring fold

**Location:** `_lym/discussion/decision-record.md:126`

**Issue:** The fold set holds seven `//testtiming:keep` tests (`cmd/lym/main_test.go:62`, `exitcode_test.go:45`, `:91`, `:133`, `jsonhelp_test.go:75`, `shortcuts_test.go:63`, `prerunlogging_test.go:40`).
`pattern/PATTERN-test-speed.md:185` says "Two stacked keeps stay an error", and `internal/testcover/keep.go`'s `ScanKeeps` maps one reason per top-level test.
D5's carry and D6's fold cannot both hold.

### [MEDIUM] D7's proof that each package ran rests on per-call totals

**Location:** `_lym/discussion/decision-record.md:151`

**Issue:** `internal/gatecli/report.go`'s `callCounts` holds slug, label, start and discovered, passed, failed and skipped totals, with no package.
A call that skipped one of the six packages looks the same.
The per-package evidence is `latestCost`'s `measured` and `host` in each `package_costs` row.
The record also states the `latest` entry with no observed result.
`lym gate report --slug test-cut-cli-misc`, run this round, shows only `tier: 2` baseline rows for these packages, with no `latest`.

### [MEDIUM] D2 lists families that its own criterion excludes

**Location:** `_lym/discussion/decision-record.md:52`

**Issue:** Every `internal/orchengine` test file is `tier0`, and the tests drive `Watcher.Tick` through `watchEnv` over `fakeSession`, `fakeClock` and the fake creel (`internal/orchengine/watcher_test.go:224-305`).
None of them reaches a rule through a real hub, a spawned process, git or a watcher loop, which is D2's criterion.
`internal/orchengine/usagelimit.go#recordUsageLimit` is already a pure function over `State`.
`internal/driftengine/paths.go#metaDirFor` is a pure one-liner.
Both stand in D2's moving list, against D2's clause that a rule already pure does not move.

### [MEDIUM] The test-growth-guard open risk defers a fact the peer's code settles

**Location:** `_lym/discussion/decision-record.md:204`

**Issue:** The board entry `test-growth-guard` defines its baseline as the top-level tests and subtests a static scan finds.
Its worktree's `internal/testreach/testcounts.go` `TestCounts` counts `t.Run` call sites, "so a table-driven test's loop counts once however many rows its table holds".
The risk's condition, rows counted one each, is false.
It leaves for later a fact the writer could have read, which the rubric's deferred-research rule flags.

### [MEDIUM] D6's fold of `TestCLITree_EveryCommand` breaks its serial run and its path citation

**Location:** `_lym/discussion/decision-record.md:137`

**Issue:** `cmd/lym/clitree_test.go:101-105` calls `t.Chdir`, and its comment says that neither the test nor its subtests run in parallel.
The wiring tests it would join call `t.Parallel`.
`pattern/PATTERN-cli-cobra.md:27-30` cites `cmd/lym/clitree_test.go` by path for the one walk of `newRoot()`, including the bare-group and unknown-subcommand checks this test makes.
D5 keeps only tests cited by name, and D8 updates only cited test, helper or fixture names.
Neither rule covers this test-file path citation.

### [LOW] The record asks the parent a question the run can settle itself

**Location:** `_lym/discussion/decision-record.md:207`

**Issue:** `## What a run is refused` lets a run put a follow-up on the board as a note.
Whether to file a `internal/driftcli` test-cut note is the writer's call, not a question only the parent can settle.
The rubric's Open risks focus flags a line that asks the parent something the writer could settle.

## Rejected

- Interactions' claim that a one-case trim drops cited checks from `TestRunnerNamespacesAndMounts`: walkthrough found it is already one command run holding every cited assertion. F2 keeps the tests where the trim does cut cited clauses.
- Bound-breaker's separate MEDIUM on D6's one-way marker rule: the same defect as F1, merged there.
- Interactions' LOW on D3's tier split: merged into F3.

## Focus departures

- "D2: check each listed rule family against the production code. Is it decided today only through a hub, process or loop, can it move with no change of behaviour within D2's bound, and is any such family left out or already pure?" — I checked the `internal/orchengine` and `internal/driftengine` families against code (F6). I did not read every production path of `internal/orchcli`, `internal/beamcli` and `lymnet/farmserve` to find families left out, so I judged no omission there.
