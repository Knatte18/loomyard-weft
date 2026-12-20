# Decision record — test-cut-webster

## Goal

Cut the test code of `internal/websterengine` and `internal/webstercli` the way the fabric engine's was cut.
Rules that tests now prove through git, a hub or a hand-written git stand-in move into a pure core with tier0 table rows.
Each package gets one shared rig and a few broad tier1 flows over real git.
Narrow tests that the rows and flows cover are deleted.
No behaviour of a webster verb changes.

## Scope

In:

- A new leaf package `internal/webstercore` (new) holding the moved rules, with tier0 table tests.
- `internal/websterengine`: rule moves, one shared rig, broad flows, deletion of narrow tests, `fakeGit` and the `planindex` fakes, bar what the tests kept as standing fakes build on (D3).
- `internal/webstercli`: rule moves into the same core, one shared rig, broad flows, deletion of narrow tests.
- A builder-call cap test in each of the two packages.
- A `webstercore` section in the leaf-packages background.
- The package docs (`doc.go`) of the touched packages, where they describe tests, rigs or fakes.
- The sections of `docs/benchmarks/test-redundancy.md` for the touched packages.

Out:

- Production behaviour: every verb keeps its inputs, outputs, refusals and their words.
- The tier3 smoke tests in `internal/webstercli` and its one tier2 tmux test: they prove what no lower tier can.
- Test kits outside the two packages, such as `internal/testkit/shedfake` and `internal/testkit/envkit`, beyond what a deleted export forces.
- Rules a lower package owns, such as `planindex`'s delta and binding, `verifytree`'s verdicts, `gateslot` and `fabriccore`: they and their tests stay there.

## Decisions

### D1 — One leaf core, `internal/webstercore` (new), for both packages

Decision: A new package `internal/webstercore` (new) holds the rules both `websterengine` and `webstercli` decide over what they read.
It imports only the standard library, runs no git, starts no process, touches no filesystem and takes no lock, like `fabriccore`.
Its inputs are plain facts in its own types, never `websterengine.State` or another reading package's type;
its outputs are a choice, a refusal with its way forward, or a path list the caller acts on.
Where a choice turns on reads made one after another, the facts say which read is due next, so a verb reads no more than before and in the same order.
A refusal or way forward that moves into the core keeps its words.

Rationale: A separate leaf package makes "no I/O" checkable by its imports and gives the rows one home, as `fabriccore` and `loomcore` did.
One core for both packages, since the CLI's rules decide over the same run state the engine reads.

### D2 — The rules that move

Decision: A rule moves into `webstercore` when a test proves it today through a real repository, a hub, `fakeGit` or a `planindex` fake.
The plan maps each one; at least these families move:

- reset: the refusals (foreign branch, batch pairing, no start commit, report head, octopus merge base, own tracked paths) and the reset target;
- the CLI's reset mode choice (host, tented, standalone keep) and whether a reset pushes the run's records;
- suspect-path evidence and audit acceptance: a blob in the report head, the start commit or the worktree, differing, side path, unverifiable, reset head;
- the merge rules: parent-merge rejection, report-head reconcile (equal, fast-forward over accepted merges, refuse), fix-commit rejection, mid-merge refusal;
- the verify gate's choices: dirty tree, retry since the first failure, earlier pre-fix head takeover, pass record;
- record-batch's post-batch outcome: only `websterengine`'s reading of the delta and bindings `planindex` computes (which result is a scope breach, a drift or a removed target, and what the batch answers), never the delta itself;
- record-batch's secret-path outcome: which added paths fail the batch and under which pattern, ahead of the report's status and of a correctness finding;
- the run level's outcomes after the Master spawn, which no flow reaches (D5);
- rebaseline after a handle binding moved a recorded hash;
- violation classification over whether a path is tracked or ignored;
- the CLI's outcome choices: `fabricSync`'s committed answer when its record fails, recover-batch's done, failed or running choice, validate's scope, the batch-pause refusal.

A function in `websterengine` or `webstercli` that is already pure and table-tested at tier0, such as batch ordering, partition, polling or `Classify`, stays where it is.

Rationale: The fabric method moves exactly the rules whose tests need git.

### D3 — No stand-in for git or another module

Decision: `fakeGit` in `internal/websterengine/gitfake_test.go` is deleted, and so are `fakeIndex` and `fakeDelta`, which stand in for `planindex`,
except what a test kept as a standing fake builds on:
`TestRun_RefusesBeforeSpawn` (`internal/websterengine/runlevel_test.go`) through `newRunFixture`,
and the record, recover and parent-merge tests D5 keeps through `newRecordFixtureOver`, `newRecoverFixtureOver` and `newBeginFixture`.
That part stays with those tests, at their tiers, as a standing fake until the LLM stand-in exists, and no new test uses it.
Every other test that exercised a git or `planindex` behaviour through them is replaced by a `webstercore` row or a step of a broad flow over real git.
These stay, as `PATTERN-test-stand-ins` names them not stand-ins:
a clock, a sleeper and an id source;
`gateFake`'s `outcome`, `head`, `recordPreFix` and `commitLog` seams, the module's own closures.
The scripted master, starter and stopper behind `websterengine.MasterHandle` (`runFakeStarter`, `runFakeHandle`, `erroringStarter`, `recordingStopper`),
the scripted gate fixers (`fakeFixer`, `fixerScript`)
and `gateFake`'s `verify`, `readLog` and `changedPaths` seams are stand-ins for `shuttleengine`, for `gatefixer` and for `verifytree` and git.
`shuttlefake.Reed`, `shuttlefake.Engine` and the engine tests' scripted fork audits `recordAudit` and `writesEngine` are stand-ins for `reedengine` and `claudeengine`.
The CLI's `verbsFakeMasterStarter` and `verbsDiedMaster`, its `failingInstructionFiles`, `reedUp` and `openFabric` error closures,
its hand-written gate and fabric config text, and its hand-written report, `outcome.yaml` and fixer reply text
are stand-ins for `shuttleengine`, for `websterengine`, `reedengine` and `fabricengine`, for `gateslot` and `fabricengine` config, and for agent output.
The existing tests built on them stay as standing fakes only until a row or flow holds their rule, as `PATTERN-test-stand-ins`' Standing fakes section allows;
no new test uses them.
After the cut no tier0 test reaches a git read through the geometry:
after a whole-package `lym gate test --no-carry --tier 0 <package>` call of each package on the final tree,
that package's tier0 `git_calls` read right after it with `lym gate report --slug test-cut-webster` is 0,
and that row's `latest.measured` equals, to the second, the `start` of the call's tier0 row in the report's `tier_runs`, found by its `call_id` and named beside the figure.
`--no-carry` makes the call run the tier and record its costs, since a carried tier writes a record with no package costs,
and the report's `latest` is then an older costed record of the slug, possibly from a tree before the cut.
The report read without `--slug` shows 0 for both packages' tier0 rows today, from other tasks' runs.

Rationale: `PATTERN-test-stand-ins` holds git real and forbids a hand-written stand-in for one repository module;
`fakeGit` and the `planindex` fakes predate the rule and are what keeps most of the tier0 engine tests narrow.
`MasterHandle`'s one production filler is `*shuttleengine.Run`, which both `runnerMasterStarter` adapters return (`internal/webstercli/cli.go`, `internal/loomcli/cli.go`),
so a scripted handle simulates `shuttleengine`;
`docs/research/no-fake-other-modules/webster-shed.md` lists the scripted master, the scripted gate fixers and `gateFake`'s `verify`, `readLog` and `changedPaths` seams as stand-ins with real replacements,
and keeps only `gateFake`'s other seams as the module's own.
A nil `Git` means the real repository on disk (`internal/websterengine/geometry.go`), and tier0 tests that build a `Geometry` without `Git` and read no git,
such as those in `webstergeom_test.go` and `planbaseline_test.go`, stay under D2;
so the check is that tier0 reaches no git, not how the field is set.

### D4 — One shared rig per package

Decision: Each package gets one rig file, `internal/websterengine/broadrig_test.go` (new) and `internal/webstercli/broadrig_test.go` (new).
The rig copies a hub template built once per test binary through `internal/hubforge`, seeds a plan and run state through the real writers,
and holds the package's assertion helpers.
Since `internal/hubforge` imports `internal/websterengine`, the engine's rig and flows live in the external test package `websterengine_test`.
It replaces every hub, scratch-repository and seed fixture builder of its package,
bar those of the kept tier2 and tier3 tests, the git wrapper's boundary tests
and the tests kept as standing fakes (D3, D5, D6), `newRunFixture` (`internal/websterengine/runlevel_helper_test.go`) among them.
The wrapper's boundary tests are the tests of `gitwrap_test.go` and `gitwrap_unix_test.go`, in `package websterengine`,
that pin the module's own unexported `Git` implementation in `gitwrap.go` through its probes, such as `headSHA`, `dirty` and `otherWorktrees`;
they keep one internal scratch-repository builder, `gitwrapNewScratchRepo`, since the wrapper is I/O no core row reaches.
The tests in those files of rules D2 moves, such as report-head reconcile and the mid-merge refusal, follow D7 like any other narrow test.
Every other tier1 test in `package websterengine`, outside `gitwrap_test.go` and `gitwrap_unix_test.go`,
either becomes a step of a D5 flow through the exported API or have their rule moved into a `webstercore` row before they are deleted, per D7;
once they are gone, no test but the wrapper's boundary tests calls `gitwrapNewScratchRepo` or the merge helpers of `gitwrap_test.go`.
A helper nothing uses after the cut is deleted.

Rationale: The packages carry several near-parallel fixtures built from the same pieces;
one rig per package is the fabric method's second step.
An internal test cannot import the external rig, and an internal rig cannot import `internal/hubforge`, which imports `websterengine`,
so the wrapper's own tests keep their builder.

### D5 — Broad flows of the engine

Decision: `internal/websterengine` keeps a few tier1 flow tests, each one family run end to end through the package's exported API over a rig hub, with `t.Run` steps:

- the batch bracket: begin-batch, the failed-batch re-check (`websterengine.RecheckFailedBatch`) and accept-audit;
  accept-audit runs over seeded findings that name no contract file, so it reads no session transcript (`contractWritesFor` in `internal/websterengine/contractevidence.go`);
- the verify gate, running `verifytree.Verify` over the rig's repository: dirty tree, clean pass, a parent merge above the fix base, an earlier pre-fix head, the geometry hold;
- reset and archive, with their refusals reached through real state.

A new git effect extends its family's flow, never a test of its own.
A flow asserts outcomes the API returns and the repository state it leaves, never the text of a message.

The run level has no flow: every run-level outcome after the spawn is a `webstercore` row, and the pre-spawn refusals stay in `TestRun_RefusesBeforeSpawn`.
Record-batch, recover-batch's spawn and attach, accept-audit on a contract file, suspect evidence, the uncommitted-paths prompt and the parent-merge wedge are in no flow either:
record-batch needs a fork audit, accept-audit on a contract file reads session transcripts,
and the recover spawn or attach needs a starter or a reed, which a test reaches only through `shuttlefake` or a scripted fork audit.
The choices among them that D2 lists, suspect evidence, audit acceptance and recover-batch's done, failed or running choice, are `webstercore` rows;
the prompt's wording is no rule (D7).
Their wiring stays held by the existing tests, kept as standing fakes until the LLM stand-in exists:
`internal/websterengine/recordbatch_git_test.go`, `recoverbatch_git_test.go` and `parentmerge_test.go` on `recordAudit` and `shuttlefake`,
and `TestAcceptPendingAudit_ContractFiles` (`internal/websterengine/contractevidence_test.go`) on `writesEngine`.
Moving one of them onto the rig is no new use of its stand-ins.
The parent-merge wedge leaves the flow list on this ground, so D5 keeps three flows, not the four the added entry 'D5 drops the run-level flow' names.

Rationale: The flows prove that reads, core choices and effects wire together; the rows prove each choice.
`TestParentMergeBetweenForkCommitAndRecordBatch` is kept because the wedge broke before and a wedged run is a corrupted run state.

### D6 — Broad flows of the CLI

Decision: `internal/webstercli` keeps a few tier1 flow tests entering through the `lym webster` cobra verbs over its rig hub:

- the bracket verbs: begin-batch, recover-batch on its re-check path and accept-audit;
- reset: host and tented, the pair's own branch only, planted links refused, the records push;
- wiring and pre-run: standalone, a wrongly entered hub, a stale stamp, `fabricSync` at several path depths;
- the `verify` verb against real shell processes, folded from its own scratch repository onto the rig.

fix-plan and fix-verify are in no flow: each starts a fixer agent through the CLI's starter and reed (`internal/webstercli/fixplan.go`, `internal/webstercli/fixverify.go`),
which their tests reach only through a hand-written reply and a scripted `shuttlefake.Reed`.
Their existing tests stay as standing fakes until a `webstercore` row or a flow without an agent holds their rule, per D7's last-but-one sentence.
record-batch and its secret-path guard, whose matcher sits in `RecordDeps.SecretPaths`, are in no flow either: a recorded batch needs a fork audit, which a test reaches only through `shuttlefake.Engine`.
record-batch's post-batch outcome and the guard's secret-path outcome are D2 rows;
the wiring of both stays held by `TestRecordBatchCmd_Envelope` in `internal/webstercli/verbs_test.go` and `TestRecordBatchCmd_SecretPaths` in `internal/webstercli/secretpaths_test.go`,
kept as standing fakes until the LLM stand-in exists.
The verify-parity test, which holds the three verify gates to one verdict, stays.
The tier0 cobra and wiring tests fold into table tests over the verbs and modes.
The tier3 smoke tests and the tier2 tmux test stay as they are.

Rationale: Same method as D5 at the verb surface; the parity test guards that a landing and Webster never disagree on a verdict, which is critical.

### D7 — Which narrow tests go

Decision: A test is deleted when a `webstercore` row or a kept flow covers its rule, when it re-checks a rule a lower package tests,
when it pins the wording of a message, refusal, way forward or template, or when it pins one past finding a row or flow now covers.
A core row asserts which refusal or choice the rule returns, such as its kind and the verb its way forward names, not its whole text.
A template test keeps only what `PATTERN-test-speed` lets a stencil test pin: a marker set, a Fill round-trip, a Go-filled marker's position or a value Go fills.
A test whose rule no row or flow holds yet is not deleted until one does.
A `//lym:seam` marker on a test that is folded or deleted moves to the test that now reflects over the same declaration.

Rationale: The board entry's "No rule is left untested" bounds the cut; wording is held by review, not by tests.

### D8 — A builder-call cap per package

Decision: `internal/websterengine/builderbudget_test.go` (new) and `internal/webstercli/builderbudget_test.go` (new) are tier0 tests over `scankit.RequireFixtureBuilderCap`,
each capping its package's call sites into `internal/hubforge` and `internal/gitkit` at the count measured after the cut.
Its advice names extending the family's flow or adding a `webstercore` row.

Rationale: `PATTERN-loom-core` records that earlier one-run cuts regrew; the cap keeps the cut.

### D9 — Measure and state the figures

Decision: The change description gives, for `internal/websterengine` and `internal/webstercli`:
the lines of the package's `_test.go` files and its top-level test functions, before on the merge base and after on the change;
and its tier1 git calls, before and after, each from a whole-package `lym gate test --no-carry --tier 1 <package>` run,
read as `git_calls` from `lym gate report --slug test-cut-webster`'s `package_costs` newest cost right after that call.
The before run is made on the tree before the first card edits a test of the package, and the description names, beside each figure, the call's count of tests run and its start time,
as evidence the figure is that whole-package run's.
For `internal/webstercore` (new) it gives the after figures alone, since the package is new, and states its tier1 git calls as none, its tests being tier0.
It gives no wall-second target.
Neither package has a tier1 baseline today, so the gate judges a tier1 run against the package's tier2 baseline (`PATTERN-test-speed`).
When the gate reports a cost finding for a package, the change raises it with `lym gate baseline raise <package> --reason <why>` and names the rise and its reason in the description.

Rationale: The board entry asks for these figures; `PATTERN-test-speed` states a cost aim in counts from `lym gate report`.
`lym gate report` on 2026-12-19 showed no tier1 baseline for either package, and tier2 baselines of 1870 for `websterengine` and 2322 for `webstercli`.
Without `--slug`, `package_costs[].latest` is the newest of the records the report reads, of any slug or host (`packageCostRows` in `internal/gatecli/report.go`):
the tier1 newest `git_calls` it showed then, 1936 and 2149, came from other tasks' runs, and with `--slug test-cut-webster` it showed no latest cost yet.
Other runs that touch `internal/webstercli` can write a newer cost between this task's call and an unscoped read.
Both figures of a pair come from the same kind of run, so a landing between them shows in neither alone.

### D10 — A `webstercore` leaf section, no PATTERN entry

Decision: `pattern/PATTERN-leaf-packages.md` gains a `webstercore` section with its closed import set, the standard library alone (D1).
The leaf-packages entry line does not change.
This task adds no PATTERN entry and no background file.

Rationale: The leaf-packages background gives each leaf package a section, so the new leaf takes one;
the added entry "No PATTERN entry of its own for the webster cut" rules out an entry of this task's own.

### D11 — Refresh the redundancy report

Decision: Once the cut is done, this command rewrites the three packages' sections of `docs/benchmarks/test-redundancy.md`:

`go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./internal/websterengine,./internal/webstercli,./internal/webstercore`

The run judges tier0 tests only, so the tier1 flows of D5 and D6 land under each section's no-coverage list as skipped.
Its stderr line `redundancy: <pkg> (<n> tests)` for each of the three packages is the evidence it reached them, and the change description quotes those lines.

Rationale: The report names tests of both packages, among them kept candidates the cut deletes; `PATTERN-test-speed` has a `-pkg` run rewrite only its own packages' sections.
The tool facts the command rests on, all in `cmd/testtiming`:

- `splitPatterns` (`splice.go`) hands each `-pkg` value to `go list` unchanged, and `go list internal/websterengine` answers that the package is not in std, so each pattern takes `./`.
- A `-pkg` run splices into the existing report, and `requireSameTags` (`splice.go`, called in `redundancy.go` before measuring) refuses, writing nothing, any tag set other than the report header's `integration,tmux` (`docs/benchmarks/test-redundancy.md`);
  `TestSpliceReport` and `TestSpliceReportRejectsReportWithoutTagsHeader` in `splice_test.go` pin the splice.
- `-redundancy` defaults its tags to `tier0,tier1,tier2` (`redundancy.go`), which that check refuses, so the command names the header's tags.
- `tierSelection` (`main.go`) ignores tags that name no tier and selects tier0 when none is left, which is why the run judges tier0 tests only.

A run under the tier tags would need a whole-report rewrite, touching every package's section, which lies outside Scope;
the stale whole-report header is a follow-up note.

### Added after Discussion (parent, 2026-12-19): No PATTERN entry of its own for the webster cut

Decision: F6: this task adds no PATTERN-webster-core entry and no other PATTERN entry. The test-cut method stays in PATTERN-test-speed's Test economy section and in test-growth-guard's text, which every test-cut task follows; the concurrent test-cut runs (test-cut-shuttle, test-cut-reed, test-cut-dobby-batten, test-cut-board-creel-slack, test-cut-shed, test-cut-loom-plan, test-cut-cli-misc, test-cut-gate-report, test-cut-landing-fabric) get the same call.

Rationale: Every instruction for one job exists once; ten near-identical per-package entries would breach PATTERN.md's headroom and say the same thing ten times.

### Added after Discussion (parent, 2026-12-19): D11 runs testtiming with the report's tags

Decision: F1: take the first way. D11 runs go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./internal/websterengine,./internal/webstercli,./internal/webstercore, states that the run judges tier0 tests only and lists the tier1 flows as skipped, and names the stderr line 'redundancy: <pkg> (<n> tests)' as the evidence; the acceptance criterion follows.

Rationale: It keeps the criterion that no deleted test is the only holder of a rule, with a command that runs, and stays inside the task's scope.

### Added after Discussion (parent, 2026-12-19): D3 exempts no stand-in of another module

Decision: F2: take the review's fix. D3 drops the exemptions for the scripted master behind MasterHandle and the scripted verify and gate-fixer closures; it keeps the clock, sleeper and id source, and gateFake's own outcome, head, recordPreFix and commitLog seams. D5's run-level flow drives Run through realMasterStarter over a real shuttleengine.Runner, and the verify-gate flow runs verifytree.Verify over the rig's repository. Existing tests on the listed stand-ins may stay until a row or flow holds their rule; no new test uses them. An outcome realMasterStarter cannot reach without an LLM goes to a core row.

Rationale: PATTERN-test-stand-ins bars stand-ins for another repository module, and the operator bars tests that imitate real behaviour; a cut that adds new fakes would trade one debt for another.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (arbiter, 2026-12-19): D5 drops the run-level flow

Decision: Review F2 (round 2): take its way (a). D5 drops the run-level flow bullet; no new test drives Run through realMasterStarter. Every run-level outcome after the spawn becomes a webstercore row, as the added entry 'D3 exempts no stand-in of another module' already sends an outcome realMasterStarter cannot reach without an LLM to a core row: no LLM stand-in exists yet (docs/research/no-fake-other-modules.md), so none is reachable. The pre-spawn refusals stay in the existing tier0 TestRun_RefusesBeforeSpawn (internal/websterengine/runlevel_test.go) as a standing fake, with realMasterStarter, until the LLM stand-in exists. The acceptance criterion on D5's flows drops the run level. D5 keeps its other four flows.

Rationale: The only runner a test has runs over shuttlefake.Reed and shuttlefake.Engine, which D3 bars from new tests, and a batch begins only when a Master agent calls the webster verbs, so the flow cannot be built inside this task; building the LLM stand-in lies outside Scope. The added entry's last sentence already gives the core row as the home of such outcomes, so the board entry's 'No rule is left untested' holds.

### Added after Discussion (arbiter, 2026-12-19): recover-batch's agent path stays out of D6's bracket flow

Decision: Round-2 verification of review F3: D6's bracket-verbs flow takes recover-batch only on its re-check path, which returns before websterengine.RecoverSpawnOrAttach starts a recovery agent (internal/webstercli/recoverbatch.go). Its spawn-or-attach path, which reaches the agent only through the CLI's starter and a scripted shuttlefake.Reed (internal/webstercli/verbs_test.go), is in no flow: its existing tests stay as standing fakes until a webstercore row or a flow without an agent holds their rule, per D7's last-but-one sentence, as D6 already says for fix-plan and fix-verify. recover-batch's done, failed or running choice is the D2 webstercore row.

Rationale: D3 and the fifth acceptance criterion bar new use of shuttlefake.Reed and the CLI's master starters, so a flow over the spawn path cannot be built; D6 already settles the same case for fix-plan and fix-verify the same way.

### Added after Discussion (arbiter, 2026-12-19): New flows write gate and fabric config through configengine.Set

Decision: Round-2 fixer's deferred self-check finding (D3's config-text ban against D6's verify and wiring flows): a new flow, the D6 verify flow, the wiring flows and the bracket flow included, writes the gate.yaml and fabric.yaml it needs through configengine.Set over gateslot's and fabricengine's own templates, setting the tier command and other values as key-value pairs, and edits no byte of the file, as PATTERN-test-stand-ins requires of a config file. Neither the hand-written text of verifyGateConfig (internal/webstercli/verify_integration_test.go) nor seedHubGateConfig's string replace of the template (internal/webstercli/refusedverb_helper_test.go) is used by a new test. Where configengine.Set cannot set a value a flow needs, the test that needs it stays as a standing fake on its own fixture, exempt from D4's one-rig criterion, and the change description names it and the value.

Rationale: PATTERN-test-stand-ins already names the writer: 'a config file by configengine.Set over that module's template. The test edits no byte of either.' The fixer's premise that gateslot offers no writer that sets a tier misses configengine.Set, so neither of its options, an exemption or a blanket standing fake, is needed.

### Added after Discussion (parent, 2026-12-19): Round-2 calls: no run-level flow, and the review's fixes for F1, F3, F4 and F5

Decision: F2: option (a). D5 drops the run-level flow; every run-level outcome after the spawn becomes a webstercore row, the pre-spawn refusals stay in TestRun_RefusesBeforeSpawn as a standing fake, and the D5 criterion drops the run level. F1: D10 adds only the webstercore section to pattern/PATTERN-leaf-packages.md, the PATTERN changes section goes, and Scope, the criterion, open risk 2 and the auto-mode note follow, as the review's fix states. F3: D3's no-new-use list adds shuttlefake.Reed, shuttlefake.Engine and the webstercli stand-ins the review names, and fix-plan and fix-verify leave D6's flow and keep their tests as standing fakes. F4: the tier0 and tier1 measuring calls run with --no-carry and name the measured time. F5: D4 covers every other tier1 test in package websterengine outside the gitwrap tests by rule, not by list.

Rationale: No LLM stand-in exists and the operator bars imitations, so outcomes that need an agent go to core rows; the other four fixes are the review's own and need no design.

### Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file

Decision: Every redundancy run of this task is go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-<task slug>.md, with tier2 added to the tags when a measured package holds tier2 tests. It replaces the integration,tmux spelling in this record's earlier entries. The file is not committed; the plan names the stderr line 'redundancy: <pkg> (<n> tests)' and the report's candidate list as the evidence.

Rationale: With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.

### Added after Discussion (answerer, 2026-12-19): The redundancy criterion follows the per-task report; D6's tented reset step is not dropped

Decision: (2) The acceptance criterion on docs/benchmarks/test-redundancy.md is replaced by: Review: the change description quotes each of the three packages' 'redundancy: <pkg> (<n> tests)' line from the uncommitted .scratch report and names its candidate list; docs/benchmarks/test-redundancy.md is not edited. (1) The requested drop of the session-side tented step from D6's reset flow is NOT recorded: D6's 'host and tented' stands. Its stated reason does not hold, since a tier1 test reaches resetTented without Landlock or a real tent by t.Setenv of tenting.InsideEnv and tenting.CodeStoreEnv (the hub's git common dir); the step RefusesAnotherTargetInATentBeforeAnyLock of TestResetForTent_MovesOnlyTheOwnBranch in internal/webstercli/hostreset_test.go does this today. Add to card 18 a session-side tented step through the reset cobra verb for the two refusals, a target other than report-head and no broker. Keep the existing property that the target refusal comes before any lock. The step sets process-global env, so it, and the test holding it, must not call t.Parallel where t.Setenv forbids it.

Rationale: The parent's entry makes the redundancy report an uncommitted scratch file, so a criterion that needs committed sections in docs/benchmarks/test-redundancy.md cannot hold. No test seam is absent for the tented route: tenting.InCodeStore (internal/tenting/hostgit.go) reads only two environment variables and the checkout's common dir, so D6 can be met. It rests on: Decision record: 'Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file' (The file is not committed; the plan names the stderr line and the candidate list as the evidence), the acceptance criterion on docs/benchmarks/test-redundancy.md and D11; D6 'reset: host and tented, the pair's own branch only, planted links refused, the records push'; Constraints, PATTERN-test-speed 'tests call t.Parallel unless they touch process-global state'.

### Added after Discussion (parent, 2026-12-19): Plan review's undriven focus entries are accepted

Decision: F13: accept the gap; the next plan round does not drive focus entries 1, 3, 4 and 8 in full.

Rationale: The redundancy report after the cut and the code review check each deleted test against the kept rows, which catches a dropped rule at lower cost than a full branch-by-branch plan read.

## Constraints

- `PATTERN-test-speed`: each test opens with `tiergate.Require` at the lowest tier its real modules run in; core rows are tier0, flows tier1; tests call `t.Parallel` unless they touch process-global state.
- `PATTERN-test-isolation`: test packages use `internal/testkit/testmain#Main` and hermetic git; hub fixtures come from `hubforge`.
- `PATTERN-test-only-code`: a production function only deleted tests called is deleted or reached from a `main` package; test helpers live in `_test.go` files.
- `PATTERN-file-length`: no production file passes 1000 lines; `internal/websterengine/recoverbatch.go` and `internal/websterengine/runlevel.go` stand above it on the ratchet, so each may only shrink.
- `PATTERN-refusal-way-forward`: a refusal moved into the core still names its way forward.
- The exported API that `internal/testkit/shedfake` and `internal/testkit/envkit` use from `websterengine` stays, or those kits change with it.

## Auto-mode assumptions

- The picks of D1 and D3 were made without the operator; the support log's question ledger gives each rationale.
- Real-git flows in place of `fakeGit` tests keep each package within its time budget; D9 handles a cost rise.

## Open risks

- `baseline-stale-branch` changes `internal/webstercli/verify.go`; a rule move there may meet its change at merge.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 3: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-3-review.md; fixer report: _lym/reviews/discussion/round-3-fixer-report.md.
  - d5-run-level-flow-unbuildable (class consistency, severity MEDIUM, open in rounds 2, 3)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F5 (class decision, severity MEDIUM, open in rounds 1)
  - classify-violation-real-git-untested (class design, severity MEDIUM, open in rounds 1)
  - failing-verify-gate-untested (class design, severity MEDIUM, open in rounds 1)
  - loosened-check-dropped-assertions (class decision, severity MEDIUM, open in rounds 1)
  - mid-merge-step-cannot-fail (class design, severity MEDIUM, open in rounds 1)
  - suspect-rules-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- Each moved rule of D1 and D2 has tier0 table rows in `internal/webstercore` (new) whose expected values are literals, and `websterengine` or `webstercli` calls the core function for that choice.
- Review: `internal/webstercore` (new) imports only the standard library (D1).
- The kept flows of D5 and D6 and the kept tests pass, and no kept test's expected value changes.
- Review: each refusal and way forward moved into `webstercore` keeps its words, read from the diff (D1).
- No test file of `internal/websterengine` or `internal/webstercli` declares a hand-written implementation of the engine's `Git` interface or a stand-in for `planindex`, bar what the tests kept as standing fakes build on (D3);
  no new test uses the scripted master, starter or stopper, the scripted gate fixers, `gateFake`'s `verify`, `readLog` or `changedPaths` seams, `shuttlefake.Reed` or `shuttlefake.Engine`, `recordAudit` or `writesEngine`, or the CLI's stand-ins D3 names, and the only exemptions kept are the clock, sleeper and id source, `gateFake`'s `outcome`, `head`, `recordPreFix` and `commitLog` seams, and the standing fakes D3, D5 and D6 keep;
  no tier0 test reaches a git read through the geometry, shown by each package's tier0 `git_calls` of 0 in `lym gate report --slug test-cut-webster`'s `package_costs`, read right after a whole-package `lym gate test --no-carry --tier 0 <package>` call on the final tree, with the row's `latest.measured` equal, to the second, to the `start` of that call's tier0 row in the report's `tier_runs`, named beside the figure (D3).
- Each of the two packages has one rig file, and no other fixture builder of a hub or scratch repository bar those of the kept tier2 and tier3 tests, the git wrapper's boundary tests and the tests kept as standing fakes (D4).
- The engine's tier1 flows of D5 pass; each flow enters through the exported API.
  `TestParentMergeBetweenForkCommitAndRecordBatch` is kept and passes with unchanged expected values.
- The CLI's tier1 flows of D6 pass through the cobra verbs; the verify-parity test, the tier2 tmux test and the tier3 smoke tests are kept.
- Review: no rule is left untested: each rule a deleted test proved has a `webstercore` row or a kept flow step, checked per deleted test file (D7).
- Each builder-call cap test of D8 is tier0 and passes at the post-cut count.
- The change description states each package's test lines, top-level test functions and tier1 git calls before and after, each git-call figure from a `--no-carry` tier1 call and read with `lym gate report --slug test-cut-webster` beside its call's test count and start time, as D9 sets, and any baseline rise with its reason.
- Review: `docs/benchmarks/test-redundancy.md` holds sections for the three packages that name no deleted test, written by D11's command under the tags `integration,tmux`, and the change description quotes its `redundancy: <pkg> (<n> tests)` line for each (D11).
- Review: the `webstercore` section of `pattern/PATTERN-leaf-packages.md` states its closed import set (D10), and `PATTERN.md` gains no entry.
- Review: the `doc.go` of each touched package describes its rig, flows and core rows, with no mention of the deleted fakes.
- Every gate passes.

## Notes for the plan writer

- Batches: first the core with the engine's rule moves, then the engine's cut and the CLI's cut in parallel, each package handed to its own subagent as the board entry asks.
- `internal/fabricengine/broadrig_test.go` and `internal/loomcli/builderbudget_test.go` are the models for D4 and D8.
- D9's before runs and line counts belong in the first card, before any card edits a test.
- `internal/websterengine/config_test.go` carries a `//lym:seam` marker that D7's last sentence covers.
- The change description names, as a follow-up note, that the whole header of `docs/benchmarks/test-redundancy.md` still states the tags `integration,tmux` and so judges tier0 only (D11).

## Rulings

<!-- lym:ruling parent-a98394 -->
- Ruled by parent on 2026-12-20, on finding F5: Accept the dropped assertions: the cut trades narrow checks for broad flows by the operator's rule, and webster is not in use
<!-- /lym:ruling parent-a98394 -->
