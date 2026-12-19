# Replace board, creel and Slack narrow tests with broad flows

## Goal

Cut the test code of the board, creel and Slack packages the way `internal/fabricengine` was cut:
each rule a test now proves through a running loop, a real hub or git becomes a pure function with table rows,
each package gets one shared rig and a few broad flows that prove the reads, rules and effects wire together,
and the narrow tests those rows and flows cover are deleted.
No percentage is set; the cut goes as far as the method allows.

## Scope

In:

- `internal/boardengine` with its test subpackage `internal/boardengine/boardtest`.
- `internal/boardcli`.
- `internal/creelengine`.
- `internal/creelcli`.
- `internal/slackengine`.
- Production edits in these packages that move a rule into a pure function, and test-only helpers and `export_test.go` members the cut leaves unused.
- The lines of PATTERN background files that name a test this change deletes or renames, as D9 says.
- The ratchet entry of `internal/creelengine/verbs.go` in `cmd/lym/filelength_test.go`, lowered to the file's new line count, or removed once the file is at or under the 1000-line cap.
- A new file that takes a wait or its driving loop, added to `unboundedWaitFiles` in `cmd/lym/daemonwakeups_test.go` and named in `pattern/PATTERN-daemon-wakeups.md`'s line for its loop, as D3 says.

Out:

- `internal/slackcli`, `internal/creelconfig` and `internal/hubboard`.
- The kits under `internal/testkit/`, `creelfake` and `boardkit` among them, which other packages' tests and other test-cut runs use.
- Replacing a standing fake with the real module or a recording: that is the sweep `docs/research/no-fake-other-modules.md` orders, separate work.
- The fabric packages: board rules `internal/fabriccore` already holds stay there.
- `tier3` tests, which no gate runs and the run cannot re-prove.

## Decisions

### D1 — Rules move into pure functions inside their own package

A rule the cut moves becomes an unexported pure function in the package that owns it today, over the facts the package read.
Its table test sits in an internal test file of that package, at tier0, with expected values from literals.
No new core package is made.

Rationale: the tier1 cost of these packages sits in a few git edges of `internal/boardengine` and in `internal/creelcli`'s hub per subtest, not in rules spread over a large I/O layer,
and the entry allows the rule to stay in the package.
`internal/creelengine` already holds this shape in `resolveSender` and the reminder functions.
The test-economy rule tests an unexported helper through the surface that uses it;
these tables follow the exception PATTERN-loom-core's Goto guards section makes, a guard kept in `internal/loomcli` as a function over injected reads with tier0 rows in that package,
and the board entry allows a rule's pure function in its own package with a table test.
The exception is bounded: a table covers a decision over read facts, and the narrow cases that reached it through the exported surface go under D6;
a helper that holds no decision, such as a formatter or a decoder, is still tested through the surface that uses it.

### D2 — A moved rule keeps its behaviour

A moved rule returns the same refusal with the same words and way forward, and the package's exported API does not change, bar an exported helper only deleted tests used, which PATTERN-test-only-code removes.
Where the rule turns on reads made one after another, its facts say which read is due next, so the code reads no more than the rule needs and in the same order as before, as PATTERN-loom-core has it for `internal/loomcore`.
A table row of a refusal asserts its words and way forward from literals.

Rationale: production behaviour does not change, only the split between the decision and the reads and effects around it,
so `internal/slackcli` and the other importers need no edit, and no new read or failure path appears.

### D3 — The rule families to move, per package

The plan maps each package's rules to a table row or a kept flow, starting from these families.
Each family is marked a move, a rule still inline in a function that also reads or writes, or a fold, a rule already in a pure function.
A fold makes no production edit: its table gains the rows the deleted cases need, or a pure function with no table of its own gains one.

- `internal/boardengine`:
  - Move: `WriteHold`'s standing and repeat judgement (`internal/boardengine/holdwrite.go:66-80`);
    and in `internal/boardengine/sync.go` the progress rule `committed || len(losses) > 0` and `settleOwedPush`'s entry-equality check.
    The loop until the tree is clean belongs to `fabricengine`'s `Bolt.Sync` and is out of scope.
  - Fold: the writers' retry decision `afterOwnerPush` (`internal/boardengine/ownerplan.go`), with rows in `TestBoardWrite_PullAndPushOutcomes`;
    the registry check and no-op `Registry.Check` and `Registry.apply` (`internal/boardengine/registrysetter.go`), under `TestRegistryCheck`;
    and the by-entry merge `FabricReplay.Apply` (`internal/boardengine/replay.go`), under the tier0 `TestFabricReplay`.
  - The cases of `TestBoardWrites_UnderTheSkipVariables` (`internal/boardengine/statuspushed_integration_test.go`),
    an owner written with no commit under `BOARD_SKIP_GIT` and a status committed with no push under `BOARD_SKIP_PUSH`,
    become rows of D5's writer flows.
    The `BOARD_SKIP_GIT` row pins `SetOwners`'s `cfg.SkipGit || cfg.SkipPush` branch (`internal/boardengine/ownerset.go:190`),
    stays a `SetOwners` call and is a row of the concurrent-writer flow.
    The `BOARD_SKIP_PUSH` row pins `Board.writePushed`'s `b.skipGit || b.skipPush` branch (`internal/boardengine/board.go:488`), which `Board.SetStatusPushed` takes (`board.go:435-436`);
    it stays a `SetStatusPushed` call and is a row of the push and replay flow.
    Neither row reaches `commitBoardWriteAndPush`, which only the hold and registry writers call (`holdwrite.go:89`, `registrysetter.go:160`).
    The top-level test of each flow that holds a skip row never calls `t.Parallel`, since `t.Setenv` panics under a parallel ancestor (`statuspushed_integration_test.go:184`);
    its other rows may still run as parallel subtests, and the skip rows run as serial subtests.
    `TestApplySkipEnv` stays as the test of the environment fold, since `ApplySkipEnv` reads `os.Getenv` and is not pure.
- `internal/boardcli`, move: the run-settings refusals decided in `prepareEntrySettings` and the `refuse` functions of `internal/boardcli/runsettings.go`, over a `*boardengine.Board`;
  and the intake filtering and close decisions inside `strandListing`, `intakeImport` and `intakeClose` in `internal/boardcli/intake.go`.
- `internal/creelengine`, move: the tented send judgement inside the `Store` and `daemon` methods of `internal/creelengine/tenting.go`, under the store lock;
  the delivery action per strand inside the `worker` methods over the snapshot `internal/creelengine/deliver.go` builds;
  and the validation inside the mail verb bodies in `internal/creelengine/verbs.go`.
- `internal/creelcli` has no rule move: its cut is a fold of `TestCreelCLI` and the deletions D6 allows,
  as the board entry's "Discussion may conclude that a package needs no rule move and only a fold" permits.
  `claimFor` reads the environment, the terminal and the parent process and has no branch;
  the host routes and the broker dial always take the broker;
  and the tent-or-in-process choice is `shuttleengines.Access` and `fabricengine.InstallTentHost`, both out of scope.
  Its hub-directory rules are already tier0 and only fold.
- `internal/slackengine`:
  - Fold: the loop wait `loopWait` (`internal/slackengine/backoff.go`) and the mention-due rule `operatorMentions.due` (`internal/slackengine/knockoffmention.go`), pure with no table of their own, each gain one;
    and the thread-cursor pruning `ChannelEntry.PruneThreads` (`internal/slackengine/channelmap.go`), with rows in `TestChannelMap`.
  - Move: the retry cap and hold over attempts and times in the inbound, outbound and bridge-out paths;
    the drop-at-cap and retention reaction inside the `bridgeReader` methods of `internal/slackengine/bridgein.go`;
    and the relay start and give-up rule in `relayStart` and `RunRelay` in `internal/slackengine/relay.go`.

Each move was checked for an existing pure function by the signatures of its file's functions: each decision sits in a method or function that also reads or writes.
A moved wait, backoff or retry rule stays in the file `cmd/lym/daemonwakeups_test.go`'s `unboundedWaitFiles` lists for its loop,
such as `internal/creelengine/deliver.go`, `internal/slackengine/relay.go` or `internal/slackengine/holder.go`.
A new file that takes the wait or its driving loop itself is added to the list, and `pattern/PATTERN-daemon-wakeups.md`'s line for the loop names it, in the same change;
a pure decision moved out of the loop holds neither, so its file joins no list.

Rationale: the moves are the families where a test drives a whole loop, socket or git cycle to prove one decision,
so a table row replaces several scenario cases;
the folds name rules already pure, so the plan adds rows there and moves nothing.

### D4 — One shared rig per package

A package's broad flows are tests of its external test package, entering through its exported API,
and their support moves into one rig file in that test package; `internal/creelengine`'s store and daemon builders share it.
`internal/creelcli` has no external test package, since every test file there is `package creelcli`,
so its flows and rig stay in its internal test files, and the rig replaces the per-file builders there.
The per-file builders it replaces go, such as `internal/boardengine`'s per-concept `newXBoard` helpers,
`internal/creelcli/cli_test.go`'s `newRig`, `newHookRig` and `addHub` and `TestCreelCLI`'s `orchRig` closure over `newRig`, whose hub copies move into each flow as the hub rule below says,
and `internal/slackengine`'s per-loop harnesses.
Every helper of `internal/creelcli/smoke_helpers_test.go`, which both smoke tiers share, stays unchanged, and so do these builders:
`newSmokeHub` (`internal/creelcli/smoke_helpers_test.go:49`), which the tier3 `smoke_llm_test.go` and the tier2 `smoke_tmux_test.go` build on;
`newBrokerHub` (`internal/creelcli/smoke_broker_test.go:121`), which builds on `newSmokeHub` (`smoke_broker_test.go:158`) and serves `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`, which D5 keeps;
and `newStubbedDelivery` (`internal/creelcli/delivery_test.go:187`), which builds no hub and wires stubs into the delivery of a hub its caller passes.
D1's tables over unexported functions need no rig.
The rig holds no helper that builds a hub or a repository: each flow calls `internal/hubforge` or `gitkit` itself and takes `*hubforge.Hub` directly, never wrapped in a fixture type of its own.
`internal/slackengine`'s rig carries the existing Slack stand-ins over unchanged and writes no new answer content into them.

Rationale: one rig is the model's second step, `762fdbfba`;
the hub rule of PATTERN-test-isolation binds every tier1 rig;
and a builder call left in each flow keeps D7's cap counting each hub step.

### D5 — The broad flows each package keeps

- `internal/boardengine`, tier1: a sync flow in `internal/boardengine`, merging `TestSync_Scenario` and `boardtest`'s `TestSync`, so `boardtest` keeps no hub test;
  a concurrent-writer flow over the owner, hold and registry writers as one table;
  a push and replay flow over the pushed-status, push-replay and Bolt-replay tests;
  and an origin-reconcile flow over the ended-set and reconcile tests.
  Tier0: one broad test per verb family over a temp-dir board, the store and the `Board` facade together, since the facade tests repeat the store tests.
  `boardtest`'s tier0 concurrency tests stay: they guard lost writes.
- `internal/boardcli`: `TestCLI` keeps only CLI-owned steps: output shapes, exit codes, warnings, board-path resolution and one refusal per family to prove wiring.
  Intake becomes one table-driven verb flow.
  `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt` and `TestListedAccountCells` stay;
  `TestTriageStart` keeps one refusal and the start.
- `internal/creelengine`: the daemon tests over the socket stay as its flows;
  the store tables keep at least one case per rule family D3 does not move, plus the cases D6 keeps.
- `internal/creelcli`, in its internal test files as D4 says: `TestCreelCLI` copies only the hubs its steps need.
  `hubgeom.CreelGeometry` derives the socket, journal, lock, daemon log and flag directory from the hub path alone, so the steps on one hub share its daemon, socket and journal.
  Pair slugs separate none of the rest a daemon carries:
  what `startDaemon` hands `creelengine.Run` at start, the rig's fake delivery, daemon clock, bridge and `parentLive` (`internal/creelcli/cli_test.go:411-441`),
  and the journal's one id counter (`internal/creelengine/fold.go:318`).
  The client clock and the client seam are one per rig as well (`cli_test.go:361-385`), and each fake clock keeps every wait it was handed.
  A step runs on the shared hub and daemon, in order and on pair slugs of its own, only when it asserts no literal message id and no empty or unfiltered log,
  sets no daemon start option, adds no pair, holds no hub lock, sets no delivery-wide fault, awaits or advances no wait of either clock,
  uses no program's mailbox and no hub-level strand, and reads only fake delivery state of its own strands.
  Each subtest of `TestCreelCLI` is placed as follows, by its line in `cli_test.go`:
  - The shared hub and daemon: the daemon beside a live daemon (`:689`), read into an output that cannot be written (`:1595`), a refusal into an output that cannot be written (`:1826`) and a program client in a non-orch strand's pane (`:2176`);
    and, needing a hub but no daemon, the hub subdirectory refusal (`:663`), the daemon's hub-path refusals (`:679`) and the group help (`:1079`).
  - A hub of its own with no daemon on its socket: a verb with no daemon (`:744`), hook-wait with no daemon (`:1481`), the malformed journal line (`:704`)
    and every Go client call against a daemon that never answers (`:2340`), which listens on the socket itself.
  - A hub and daemon of its own for a literal id or an empty or unfiltered log:
    post refuses a wrong form (`:755`, an empty log at `:773`), post `--expect-reply` (`:982`, ids 1 and 2), read as text and envelope (`:1247`, ids 1 and 2),
    the stalled log event (`:1202`, one stalled event in the whole log), the hook-read steps (`:1321`, `:1343`, `:1365`, `:1387`, `:1408`)
    and the hook-wait steps (`:1444`, `:1493`, `:1529`), each asserting `hookLine` ids or `log --id 1`.
  - A hub and daemon of its own for a pair, a lock or a start option:
    post `--parent` (`:778`, pair `b` at `:780`, no posted event at `:796`), the tented post `--parent` (`:821`, pair `b` at `:823`, `parentLive` set before start at `:833`),
    the run-relay post `--parent` (`:849`, pair `t` at `:851`, the dobby lock at `:864-873`)
    and the cross-machine gate (`:2254`, its bridge set before start at `:2268`).
  - A hub and daemon of its own for journal records planted before the daemon starts: the carried entry (`:1225-1236`) and the inbound mail (`:1284-1298`).
  - A hub and daemon of its own for a clock wait: receiver_live (`:950`), post `--wait-reply` unanswered (`:1022`), the EXTERNAL outcomes (`:1091`),
    the two stall steps (`:1146`, `:1177`), the reminded event (`:1559`), a waiting verb's envelope (`:1630`) and read of a returned message (`:1854`).
  - A hub and daemon of its own for delivery-wide state: post `--interrupt` (`:931`), which asserts every interrupt the delivery recorded,
    and a verb whose answer cannot be written (`:1736`), which sets the delivery-wide interrupt error at `:1777`.
  - A hub and daemon of its own for the hub's orch or a program's mailbox: the steps `orchRig` builds today (`:1986`, `:2016`, `:2041`, `:2089`, `:2128`, `:2197`, `:2217`, `:2310`)
    and the reply probe from a non-orch pane (`:2065`), which posts to the hub's orch.
  - The cross-hub post and read step (`:620`) copies its second hub itself through `internal/hubforge`, as `addHub` does today.
  - Each `hubs` step (`:491`) keeps a fresh registry and copies the hubs it records, since it asserts on every hub its registry lists;
    the removed shortname record is one of them.
  - No hub: the standalone repository refusal (`:476`), the pid line writer (`:730`), the daemon log truncation (`:1889`), which keeps its own temp directory,
    the daemon reap (`:1934`) and the Go client outside a hub (`:2407`).
  It keeps the CLI-owned flows: `hubs`, cross-hub post and read, `post --parent`, tented `--parent`, and the post, wait and read cycle.
  `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` keeps every behaviour `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` say it holds, refusals included, and the step functions those files name;
  only calls that repeat a held behaviour go.
- `internal/slackengine`: one flow per loop (inbound, outbound, bridge in, bridge out, holder, keeper, relay) over the shared rig,
  with the D3 rules as tables.

Rationale: the shared hub takes the hub copy off each step it holds, and every other step keeps its own copy, since it reads daemon-wide state;
the rest of the cut of `internal/creelcli`'s hub copies comes from D6's deletions;
the broker test is the holder two PATTERN backgrounds name for the tent's security bounds.

### D6 — What is deleted

Deleted: a narrow test whose rule a D3 row or a D5 flow now holds;
a test that re-checks a rule a lower package tests, such as `internal/slackengine`'s checks of creel's own body cap and retention values, or `internal/boardcli` steps that repeat `internal/boardengine` refusals;
a test that pins a message's wording, once a D2 row holds those words, or one past finding with no other assertion;
and helpers, fixtures and `export_test.go` members nothing uses afterwards.
A deleted test's rule must sit in a row or a kept flow first.
A case that broke before, or guards lost data or corrupt records or run state, keeps a row of its own in a table or flow.

Bound: this removes guards, and what bounds it is D8's rule map, which the review checks against the diff;
a rule the map does not name keeps its test.
The map names each deleted top-level test, subtest and table case, under the family whose row or kept flow now holds its rule,
since most of the cut drops subtests and cases inside top-level tests D5 keeps:
`TestCLI`'s steps, `TestCreelCLI`'s subtests, `TestStore_Mail`'s cases and the `internal/slackengine` loop tests' subtests among them.

Rationale: the method's last step, as in `42172d7c2` and `de651725f`.
The entry asks to delete tests that pin one past finding; the repository's test-economy rule keeps a row for a case that broke before or guards something critical, and the repository rule wins.

### D7 — A builder call cap guards the git-heavy packages

`internal/boardengine`, `internal/boardcli` and `internal/creelcli` each gain a tier0 test that caps the fixture builder call sites in their test files
through `scankit.RequireFixtureBuilderCap`, as `internal/fabricengine/builderbudget_test.go` does,
with the cap set to the count the cut leaves and a way forward naming the rule table or the flow to extend.
`internal/boardengine/boardtest` gets none: once D5 merges its `TestSync` into the engine's sync flow, it has no builder call site,
and `scankit.RequireFixtureBuilderCap` fails a directory with none at any cap; its `gitkit.HermeticGitEnv` call is exempt from the count.

Bound: the cap counts call sites into `internal/hubforge` and `internal/gitkit` alone, not calls, so a loop over one site counts once;
D4 keeps each hub step a site of its own, so a new hub step built through those packages raises the count.
It does not see `internal/boardengine`'s git through `boardkit.InstallReplay` and the `fabricengine` calls `NewBolt`, `PushPairAnchored` and `ReconcileOrigin`,
nor the raw `git init` of `internal/boardcli`'s `TestCLI` and the git its `runCLI` steps spawn.
D8's tier1 git-call figure and each package's cost baseline under PATTERN-test-speed bound those paths.

Rationale: PATTERN-loom-core's background records that earlier one-run cuts did not hold, since hub steps came back.

### D8 — The change description states the figures and the rule map

The change description gives, per package and `boardtest`:

- its test lines, `wc -l` over its `*_test.go` files, before and after;
- its tier1 git calls before and after, each from a whole-package `lym gate test --tier 1 <package>` run,
  read from `lym gate report`'s `package_costs` tier 1 `latest`, whose `measured` time falls inside that run, which shows the run reached the package and was not a cached result.
  The figure is read at once after the call, from the row of the machine that ran it;
  a `measured` time later than the call's end, or another host, means another run set the row, and the call is run again;
- a map of each rule family to the table test or flow that now holds it, naming each top-level test, subtest and table case it absorbed.

The before figures are taken on the run's tree before its first test edit, and the after figures on its final tip.

Rationale: the entry's done-when asks for the figures, and the map is what shows that no rule is left untested.
`package_costs` is hub-wide and not kept per slug, so the `measured` time ties a `latest` row to the run that set it.

### D9 — PATTERN backgrounds keep naming live holders

A test that a PATTERN background names as the holder of its rule either keeps its name,
or the background's line is repointed, in the same change, to the row or flow that now holds the rule.
Known holders in scope: the tenting tests of `internal/creelengine/tenting_test.go` that `pattern/PATTERN-agent-addressing.md` and `pattern/PATTERN-tent-exits.md` name,
`TestIntakeClose` and `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload` in `internal/boardcli/intake_test.go`, which `pattern/PATTERN-tent-exits.md` names,
`TestPeerProcess_OtherNetNamespace` in `internal/creelengine/peer_netns_linux_test.go`, which `pattern/PATTERN-agent-addressing.md` names,
`TestCreelStore_DeliverySeamImports` in `internal/creelengine/seam_enforcement_test.go`, which `pattern/PATTERN-reed-panes.md` names,
`TestDaemon_Lifecycle` in `internal/creelengine/server_test.go`, which `pattern/PATTERN-strand-broker.md` names,
and the broker tests `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` name.

Rationale: no guard checks these citations, so a deleted holder would leave a background claiming a test that no longer exists.
The overview lines in `PATTERN.md` do not change, so the change declares no PATTERN entry change.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file

Decision: Every redundancy run of this task is go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-<task slug>.md, with tier2 added to the tags when a measured package holds tier2 tests. It replaces the integration,tmux spelling in this record's earlier entries. The file is not committed; the plan names the stderr line 'redundancy: <pkg> (<n> tests)' and the report's candidate list as the evidence.

Rationale: With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.

### Added after Discussion (parent, 2026-12-19): TestTriageStart keeps its six refusals as rows over its one hub

Decision: Option (b): card 13 keeps all six of boardcli's triage-start refusals (run agent's session, a note listed twice, worktree level, no note, agent-live and agent-ended, owner machine) as rows of the kept TestTriageStart over its one hub, and drops the claim that they are boardengine's guard.

Rationale: Each refusal is a rule only boardcli holds, and as rows of one table over a hub the test already builds they cost no new hub; the cut targets hubs and duplicate tests, not rules.

## Constraints

- PATTERN-test-speed: each test names its tier through `tiergate.Require`, tier0 spawns nothing, and every run goes through `lym gate test`.
  A package whose cost rises past its baseline from a new broad flow states why with `lym gate baseline raise`; no package here has an entry in the gate config's budget exemptions.
- PATTERN-test-stand-ins: no new stand-in; a broad flow uses a standing fake only where the test it replaces already did, and git and hubs stay real.
- PATTERN-test-isolation: hub fixtures through `internal/hubforge`, never wrapped in a package's own fixture type.
- PATTERN-test-only-code: a production helper only deleted tests used goes too.
- PATTERN-file-length: a moved rule never grows a ratcheted file, and each such file's entry follows its new count in the same change.
- Test economy (`contracts/stencils/loom/loom-fragment-test-economy.md`): a table row's expected value comes from a literal, never from the code under test.

## Auto-mode assumptions

- The entry's touches list is the scope, so `internal/slackcli` is out even though the title names Slack.
- `internal/boardengine/boardtest` counts as part of `internal/boardengine`, since it lies under it and its `TestSync` repeats the engine's sync test.
- `docs/benchmarks/test-redundancy.md` is a measurement report and is not regenerated; its sections for these packages keep the run they record.

## Open risks

None.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - creelcli-no-external-test-package (class design, severity MEDIUM, open in rounds 1, 2)
  - skip-bypass-fold-drops-writer-branches (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - promote-unknown-dependency-unheld (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: each moved rule is an unexported function of its own package, with a tier0 table test in an internal test file of that package whose expected values are literals.
- D2: each moved refusal's table rows assert its words and way forward from literals; `internal/slackcli` and every other importer build and pass with no edit.
- D3: each family D3 names has tier0 table rows, or rows of the D5 flow D3 names for it, the `BOARD_SKIP_GIT` row in the concurrent-writer flow and the `BOARD_SKIP_PUSH` row in the push and replay flow, or D8's map records it as folded, with the reason.
- D4: Review: each package's flows share one rig file in its external test package, or for `internal/creelcli` in its internal test files, the per-file builders D4 names as replaced are gone, the builders it names as staying remain, and the rig holds no hub or repository builder.
- D5: new tests' intents and tiers: the four `internal/boardengine` tier1 flows and its tier0 verb-family tests; `internal/boardcli`'s intake table flow (tier0); `internal/creelcli`'s `TestCreelCLI` with one shared hub and daemon for the steps D5 places on it, a hub of its own for each step D5 places apart, a second hub its cross-hub step copies, and a fresh registry and the hubs it records for each `hubs` step (tier1); one `internal/slackengine` flow per loop (tier0).
- D5: Review: `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` still asserts every behaviour `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` list for it.
- D6: Review: every deleted top-level test, subtest and table case appears in D8's map under the family whose row or kept flow now holds its rule.
- D7: the three cap tests are tier0 and fail when the directory's builder call sites exceed the cap, and each cap equals the count the change leaves.
- D8: Review: the change description gives each package's and `boardtest`'s test lines and tier1 git calls before and after, from the runs and the `measured` times D8 names, and the per-family rule map.
- D9: Review: every test a PATTERN background names as a holder exists after the change, under the name the background gives.
- Every gate the run walks passes.

## Notes for the plan writer

- Hand each package to its own subagent in the plan's batches, as the entry asks; `boardtest` goes with `internal/boardengine`.
- `internal/fabricengine/broadrig_test.go` and the commits `836cd4121`, `762fdbfba` and `42172d7c2` are the model for the rig and the flows.
- `docs/research/no-fake-other-modules/mail-board.md` lists the standing fakes of these packages.
