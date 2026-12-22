# Decision record — test-cut-landing-fabric

## Goal

Cut the test code of `internal/landingshed`, `internal/fabriccore`, `internal/fabricengine`, `internal/fabriccli`, `internal/pairteardown` and `internal/gitrepo` the way the fabric engine's was cut.
Rules that tests now prove through git, a hub or a hand-written stand-in of another module move into pure functions with tier0 table rows.
Each package gets one shared rig and a few broad tier1 flows.
Narrow tests that the rows and flows cover are deleted.
No behaviour of a verb changes.

## Scope

In:

- The six packages above, each to the depth D1 sets.
- A new leaf package `internal/landingcore` (new) (D2), its section in the leaf-packages background and its row in `docs/overview.md`'s module tree, with the `landingshed` row there saying the core decides.
- The builder-call caps of D7.
- The `doc.go` of each touched package, where it describes tests, rigs or fakes.
- The stand-in inventory rows of D11.

Out:

- Production behaviour: every verb keeps its inputs, outputs, refusals and their words.
- New stand-ins for an LLM session or GitHub; the tests that need one stay as standing fakes (D4).
- `internal/fabriccore`'s and `internal/fabricengine`'s method and layout, which `PATTERN-fabric-core` already sets.
- Rules a lower package owns, such as `verifytree`'s verdicts, `gateslot`'s tier lists and `mergeresolve`'s resolution: they and their tests stay there.
- `docs/benchmarks/test-redundancy.md`: the redundancy runs write uncommitted scratch reports (D9).

## Decisions

### D1 — How far each package is cut

Decision:

- `internal/landingshed`, `internal/pairteardown`, `internal/fabriccli`: the full method — rule moves, one rig, broad flows, deletion.
- `internal/gitrepo`: rule moves for the few decisions it makes, then a fold of its per-operation tier1 tests into family flows.
- `internal/fabricengine`: rule moves only for a rule still decided in engine code and held only by a broad flow; no flow is cut.
- `internal/fabriccore`: a fold of its own tests, where a single-case test beside a table, such as an error-path test, becomes a row of that table; plus the rows D3 sends it.

Rationale: The board entry lets Discussion conclude that a package needs only a fold.
`fabricengine` and `fabriccore` took the method in the model commits; `landingshed`'s narrow tests are tier0 over hand-written stand-ins of other modules, `pairteardown`'s drive `Teardown` through `fakeSubstrates`, and several `fabriccli` integration tests re-check engine flows the engine's broad tests hold.

### D2 — A leaf core for landing, `internal/landingcore` (new)

Decision: A new package `internal/landingcore` (new) holds the rules `landingshed` decides over what Finalize, PR review, the fixer and ahead-align read.
It imports only the standard library, runs no git, starts no process, touches no filesystem and takes no lock.
Its inputs are plain facts in its own types, never a type of a package that reads the hub; its outputs are a choice, a refusal with its way forward, or a step list the caller acts on.
Where a choice turns on reads made one after another, the facts say which read is due next, so Finalize reads no more than before and in the same order.
A refusal or way forward that moves keeps its words.
At least these families move, as far as a test proves them today through a stand-in or a hub:

- Finalize's step choices: the merge, mark and push order, the stuck reasons, the reconcile choice, the config-change notice, lock-first and fast-forward;
- the landing queue's choices that Finalize still decides inline over reads, among leader, batch take, late arrival, bisection prefix verdicts, the culprit and the alone cases, as `PATTERN-landing` states them;
- the gate and fixer choices: flaky pass, fix cap, batch wait, narrowing trust, fixer acceptance and fix review outcome;
- owner, recheck, pre-verify and hand-off choices;
- PR review's wait and session outcomes over the PR state and session facts read;
- the parent guard, pre-merge and guarded-row choices;
- ahead-align's run decisions.

A choice already in a pure function with tier0 rows in `landingshed` stays where it is, such as `takeBatchEntries`, `memberStands`, `judgeBatchGate`, `decideQueueAction` and `joiningRun`;
only the choices Finalize still decides inline over reads move.
`landingshed.ResolvePullRequest` stays in `landingshed`, as `PATTERN-landing` names it landingshed's one resolver.

Rationale: The landing tests are narrow because Finalize decides inside code that reads through seams.
A leaf package makes "no I/O" checkable by its imports, as `fabriccore`, `loomcore` and `gatecore` do, and `internal/landingshed/finalize.go` stands above the file-length cap.

### D3 — Where the other packages' rules go

Decision:

- `internal/fabriccli`: a rule that decides a fabric verb's outcome, such as an anchor change choice now proved through `anchorFake`'s fabric seams, or remove's and reconcile-for-remove's choices, moves into `internal/fabriccore` with a row, as `PATTERN-fabric-core` requires.
  A choice of the CLI alone, such as the role guard, the envelope and the merged-PR and open-PR-head reads, stays a pure function in `fabriccli` with its table.
- `internal/fabricengine`: each rule engine code still decides that only a broad tier1 flow holds moves into `internal/fabriccore` with rows, and the engine reads the facts and acts on the choice:
  `destroygate.go`'s path and branch ownership checks (`resolvePathOwnership`, `resolveBranchOwnership`);
  `hostgitrequest.go`'s empty-commit refusal, reset choice, git floor and own-branch refusal;
  `hostrecords.go`'s missing-branch refusal, empty-commit skip and pull choices;
  `hostbolt.go`'s refusal of a Bolt HEAD with no branch;
  `rescue.go`'s choices in `PushRescue` and `rescuedBranch`;
  `configchanges.go`'s rule for a changed config file;
  `leftovers.go`'s leftover and ignore-file choices;
  `archive.go`'s tag create, keep or refuse choice and its namespace;
  the host-or-local routing of `commitweftpaths.go` and `tentrecords.go`;
  `fabric.go`'s `PairComplete` reasons and `codeworktrees.go`'s skips.
  `weftAnchorStop` and `upstreamAnchorStop` in `anchorstop.go` already take their choice from `fabriccore`.
  A rule with tier0 rows already, and a rule no test reaches today, such as those of `revert.go`, `slug.go` and `boltpushretry.go`, stays where it is;
  `refscanner.go` classifies commands for other modules, not a fabric verb, and stays.
- `internal/pairteardown`: the order and choices of `Teardown` over what it read (skip, cancel, claim, busy, sandbox clear, removal, origin seams) become pure functions in `pairteardown` with table rows; the pure functions it already has stay.
- `internal/gitrepo`: the push-remote choice and tracking ref of the push destination over config values, the record-skip and keep-newer rules and the push round's outcome mapping become pure functions in `gitrepo` with tier0 rows;
  the push error classifiers `mapPlainPushError`, `leasedPushError` and `lastLineHolding`, already pure but with no rows, get tier0 rows where they are.
  A choice already in a pure function with tier0 rows, such as `retryablePushRefusal` in `pushretry_test.go`, stays; only the choices `gitrepo` still decides inline over reads move.
  A row that feeds git's stderr text is an input row of `gitrepo`, the sole parser of that output under `PATTERN-gitrepo-client-boundary`,
  and the inventory's row for those texts in `docs/research/no-fake-other-modules/fabric-batten.md` governs it: the text is recorded stderr with its source lines, never a hand-written line.

Rationale: The board entry allows a core beside a package or pure functions in it.
Only fabric has a core whose pattern claims its rules; `pairteardown` and `gitrepo` have too few rules to warrant a package.

### D4 — Stand-ins: removed where a real module can stand, kept where none can

Decision: A hand-written stand-in of a repository module that a real module over a hub can replace is deleted once its tests are rows or flow steps:
`landingshed`'s git closures, `recordingParentMerger`, `fakeVerifyTree`, the always-alive `parentlock.Store` and the scripted resolvers on their non-conflict paths;
`pairteardown`'s `fakeSubstrates`, `runFakes`, `removeRecorder` and `recordingRemover`;
`fabriccli`'s `anchorFake` seams for fabric, cwd, board and lock reads.
A stand-in for something only an LLM session or GitHub can answer stays as a standing fake for its existing tests:
`landingshed`'s `fakeFixerSeats`, `shedfake.MergeShuttle`, `fakePullRequestAPI` and the conflict paths of its resolvers;
`pairteardown`'s `closeRecordingAPI`;
`fabriccli`'s `anchorFake` seams for reed, dobbies, hibernation, relay and gates.
A removed stand-in that a kept standing-fake test builds on stays, for that test alone:
`recordingParentMerger` under `finalize_gate_test.go` and `finalize_pr_test.go`, the git closures under `finalize_gate_test.go` and `prreview_wait_test.go`, and `fakeVerifyTree` under `prreview_wait_test.go`.
`fakeSubstrates` stays only for tests of wiring no flow reaches: the pull-request close's place in the call order, which `TestTeardown_CallSequence` and `TestEndForCancel` assert through it,
since `Teardown` and `EndForCancel` call the close inline and a flow over a hub with no pull-request record never sees it run;
the close itself stays with `TestCloseOpenPullRequest` over `closeRecordingAPI`.
A removed stand-in also stays for a test of wiring no flow reaches, such as the tests of the batch take, the narrowed gate, the gate pass and the ledger hand-off that D6 leaves without a flow.
No new test uses a standing fake or a stand-in kept this way.
A choice those tests reach becomes a D2 or D3 row, so the standing fake keeps only the wiring.
A clock, a sleeper and an id source stay, as `PATTERN-test-stand-ins` names them no stand-in.

Rationale: `PATTERN-test-stand-ins` forbids a stand-in for a repository module and keeps existing ones as standing fakes until a sweep removes them.
`internal/testkit/ghrec` stands in for GitHub but holds only the pull-request-edit recording, and a recording is made only against real GitHub,
so `fakePullRequestAPI` and `closeRecordingAPI` stay: no recording covers their scenarios.
`landingshed`'s PR session tests already run `shuttleengine.Runner` over `tmuxrec` (`prSessionWorld` in `internal/landingshed/prreview_session_test.go`).
`fakeFixerSeats` stays for the same reason as the GitHub fakes: no test of `seatengine` runs a seat over `tmuxrec`, so no session stand-in runs a fixer seat;
it is bound to its existing tests, and no new test uses it.

### D5 — One rig per package

Decision: Each of `landingshed`, `pairteardown`, `fabriccli` and `gitrepo` gets one rig file, `broadrig_test.go` (new) in its directory, holding its hub or repository builders and assertion helpers; `fabricengine` keeps `internal/fabricengine/broadrig_test.go`.
The hub rigs of `landingshed`, `pairteardown` and `fabriccli` copy a template built once per test binary through `internal/hubforge`;
since `internal/hubforge` depends on all three, those rigs and their flows live in each package's external test package and enter through exported API.
`gitrepo`'s rig builds scratch repositories and remotes without `hubforge`, so it lives in `package gitrepo` with exported names that its external tests reach too;
it replaces every near-parallel builder of the package's test files, those of `internal/gitrepo/gogit_test.go` included.
Gate and landing config a flow needs is written through `configengine.Set` over the owner's template, never as text.
A helper nothing uses after the cut is deleted.

Rationale: Each package carries several near-parallel fixtures built from the same pieces; one rig per package is the method's second step.
`go list -deps ./internal/hubforge` lists `fabriccli`, `gitrepo`, `landingshed` and `pairteardown`, so an internal test of any of them that imports `hubforge` is an import cycle; an exported name in an internal `_test.go` file is visible to the external test package.

### D6 — Broad flows

Decision: Each package keeps a few tier1 flows, each one family run end to end through the package's exported API or verbs over its rig, with `t.Run` steps; tier2 holds only what needs a live strand.

- `landingshed`: one flow, a local landing alone (Finalize's merge, guarded fast-forward and the records hand-off of a landing with no ledger seam).
  Its Deps come from `newLandingDeps` in `internal/landingshed/broadrig_test.go` (new), never from `newFinalizeAt` over `landingshed.NewTestDeps`,
  which sets `Deps.Shuttle` to a `shedfake.MergeShuttle` and carries the always-alive `parentlock.Store` and git closures D4 removes.
  `newLandingDeps` fills the seams `NewFinalize` and its resolver require with production values over the hub pair:
  `fabricengine.Open` for both fabrics, the fabric's `ReadParentTips`, the description, worktree, scratch and stencils paths,
  a `parentlock.Store` whose `Alive` is nil, so liveness falls through to `parentlock.ProcessAlive`, with an owner naming the test process,
  and for `Shuttle` the `shuttleengine.Runner` of a `tmuxrec.IdleSession`, the session stand-in for seams a test builds but never drives, since the flow reaches no conflict.
  `Queue` and `MemberDeps` stay nil, so the run lands alone.
  `LandLocally`, `ParentOwner`, `HandOver`, `OwnedElsewhere` and `AdoptSubject` stay nil, with `PushSkipped` false:
  `loomcli` fills them through unexported helpers, and its `LandLocally` starts a pusher process through `runpusher.Start`.
  With `LandLocally` nil, `decideHandOff` in `internal/landingshed/finalize_handoff.go` sends the landing down `pushParent`'s records branch, and Finalize skips each nil owner seam,
  so the flow ends at that branch and starts no pusher process.
  `VerifyCommand` stays nil, so the gate call reports no command and no gate runs.
  The ledger hand-off and the gate pass get no flow;
  their existing tests in `finalize_handoff_test.go`, `finalize_test.go` and `verifygate_integration_test.go` stay as tests of wiring no flow reaches, on D4's and D7's terms.
  The batch take and the narrowed gate get no flow either:
  in production only `loomcli`'s unexported `memberLandingDeps` fills `Deps.MemberDeps`, and a narrowed gate is a gate run, which the flow leaves out,
  though `loomcli`'s `GateNarrowingTrusted` lookup makes only exported `gateslot` calls.
  Their choices are rows instead: D2's `landingcore` rows for what Finalize decides inline, and the tier0 rows of the pure functions D2 keeps in `landingshed`.
  The existing tests that reach their wiring, in `finalize_gather_test.go`, `finalize_gate_test.go` and `verifygate_integration_test.go`, stay with the stand-ins they build on, as D4 and D7 keep a test of wiring no flow reaches.
  A failing member, bisection and the culprit are D2 rows too, since a culprit runs its fixer seat.
  No flow covers what D4 keeps as standing fakes, and a new flow sets no stand-in in `Deps.Shuttle` and reaches no conflict;
  `internal/landingshed/finalize_integration_test.go` keeps its existing `shedfake.MergeShuttle` use as a standing fake.
- `pairteardown`: an ended pair torn down over a hub with an origin, its skip, busy and claim refusals reached through real state; leftover, orphan and bench removal; hand-over; the run read.
  The existing tier2 test of a live strand stays.
- `fabriccli`: a pair's life through the verbs (clone, add, reconcile, sync status, push, remove, cleanup `--remote`); the merge scenario's envelope and exit code; an anchor change through the verbs and its queue.
  `internal/fabriccli/requiredseams_integration_test.go` stays.
- `gitrepo`: one flow each for reads, local writes (commit, stage, merge, replay, history writes), push and fetch (push, leased, retry, round, destination, remote branch and tag delete, fetch and pull), the remote-refs lock's interleavings, and tree streaming and packing.
  `internal/gitrepo/parity_test.go` and `internal/gitrepo/gogit_test.go` stay; a read the parity test holds is no step of the reads flow.
- `fabricengine`: the existing broad flows.

A new git effect extends its family's flow, never a test of its own.
A flow asserts outcomes and repository state, never the text of a message.

Rationale: The flows prove that reads, core choices and effects wire together; the rows prove each choice.
A flow's Deps hold no stand-in only where an exported production reader fills each seam its path calls.
A seam `loomcli` fills through an unexported helper is left nil, and the flow takes the path a nil seam takes:
a closure repeating that helper's calls would be a hand-written copy of `loomcli` in a seam field, which `PATTERN-test-stand-ins` names a stand-in.
`NewFinalize` requires `OpenFabric`, `OpenParentFabric`, `DescriptionPath`, `Lock.Store`, `Lock.Owner` and `ReadParentTips` (`internal/landingshed/finalize.go`),
and its resolver a `Shuttle` and the worktree, scratch and stencils paths (`internal/mergeresolve/deps.go`);
`fabricengine` exports the fabric and parent-tip reads, and `tmuxrec.IdleSession` gives a runner no test drives.
The batch needs `Deps.MemberDeps` (`internal/landingshed/finalize_gather.go`, `finalize_batch.go`), which in production only `loomcli`'s unexported builder fills (`internal/loomcli/landingdeps.go`), so it is rows.

### D7 — Which narrow tests go, and the builder caps

Decision: A test is deleted when a row or a kept flow covers its rule, when it re-checks a rule a lower package tests, when it pins the wording of a message, refusal, help or template, or when it pins one past finding a row or flow now covers.
A test D4 keeps as a standing fake is not deleted while no flow can reach its wiring.
A test of wiring no flow reaches, such as those D6 names for the batch take, the narrowed gate, the gate pass and the ledger hand-off, is not deleted though rows hold its choices.
A row asserts which refusal or choice a rule returns, such as its kind and the verb its way forward names, not its whole text.
A test whose rule no row or flow holds yet is not deleted until one does.
Deletion goes by the redundancy report, one card per package (D9).
`internal/landingshed/builderbudget_test.go` (new), `internal/pairteardown/builderbudget_test.go` (new), `internal/fabriccli/builderbudget_test.go` (new) and `internal/gitrepo/builderbudget_test.go` (new) are tier0 tests over `scankit.RequireFixtureBuilderCap`, each capping its package's call sites at the count measured after the cut;
`internal/fabricengine/builderbudget_test.go`'s cap is lowered to its post-cut count.
`gitrepo`'s cap counts its tests' `gitkit` calls, which the helper counts beside `hubforge` calls.
Guard tests stay: `internal/pairteardown/teardown_enforcement_test.go` and the source scans of `gitrepo` and `fabricengine`.

Rationale: The board entry's "No rule is left untested" bounds the cut; wording is held by review.
`PATTERN-loom-core` records that one-run cuts regrew, which a cap stops.

### D8 — Measure and state the figures

Decision: The change description gives, for each touched package:
the lines of its `_test.go` files and its top-level test functions, before on the merge base and after on the change;
and its tier1 git calls before and after, each from a whole-package `lym gate test --no-carry --tier 1 <package>` call, read as `latest.git_calls` of the package's tier 1 row in `lym gate report --slug test-cut-landing-fabric`'s `package_costs` right after that call, with the call's test count and start time beside the figure.
A call records a package's cost only when that package passes, so a before call whose package fails runs again before its figure is read, and a package that fails again is named in the change description with no figure;
`packageCostRow` in `internal/gatecli/report.go` and `checkCosts` in `internal/gatecli/ratchet.go` pin both.
The before calls run before the first card edits a test of the package.
For `internal/landingcore` (new) it gives after figures alone and states tier1 git calls as none; for `internal/fabriccore`, whose tests are tier0, it states tier1 git calls as none.
It gives no wall-second target.
A package the gate finds past its cost baseline is raised with `lym gate baseline raise <package> --reason <why>`, named with its reason in the description.
A package whose test count rises before its deletion card lands, as D9's order makes it, is raised by the first card that raises the package's test count, by a top-level test function or a subtest call, as `PATTERN-test-speed` counts them,
with `lym gate baseline raise <package> --reason <why>` naming the new tests and subtest calls.
`internal/landingcore` (new) counts 0 at the merge base, so the card that adds its first test raises it with `lym gate baseline raise github.com/Knatte18/loomyard/internal/landingcore --reason <why>`,
naming the package by its import path, since the verb refuses a directory path; the raise holds until the landing.
That raise drops the package's cost baselines until the landing, so no cost finding is expected in those cards,
and D8's before and after figures come from `package_costs`' latest cost, never from a baseline.

Rationale: The board entry asks for these figures; `PATTERN-test-speed` states a cost aim in counts from `lym gate report`, and `--no-carry` makes the call record its costs.
On 2026-12-19 `lym gate report` showed tier2 baselines and no tier1 baseline for the git-running packages, so the gate judges a tier1 run against the tier2 baseline until a raise drops it.

### D9 — The redundancy report, one package at a time

Decision: Every redundancy run of this task is `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-landing-fabric-<package base name>.md`, adding `tier2` when the package holds tier2 tests: one run and one file per package.
The runs go one after another in one card of an early batch, after the D2 and D3 rows and flows exist and before the deletion cards; no two overlap, and the deletion cards read the saved files.
The files are not committed; the report card copies each run's `redundancy: <pkg> (<n> tests)` stderr line into the change description, which names each package's candidate list.

Rationale: The board entry sets the command.
A `-pkg` run into an existing `-out` file splices into it and refuses a tag set other than the file's header (`requireSameTags` in `cmd/testtiming`), so a shared file would refuse the tier2 run of `pairteardown`.
Running one at a time keeps two runs from adding up; one large run's growth is the open bug `testtiming-redundancy-memory`'s to fix.

### D10 — A `landingcore` leaf section, no PATTERN entry

Decision: `pattern/PATTERN-leaf-packages.md` gains a `landingcore` section with its closed import set, the standard library alone, and `internal/landingcore` (new) gets a leaf import test like `fabriccore`'s.
This task adds and changes no PATTERN entry.

Rationale: The leaf-packages background gives each leaf a section; the parent ruled for the sibling test-cut runs that the method stays in `PATTERN-test-speed` and needs no entry of its own.

### D11 — The stand-in inventory follows the cut

Decision: The rows of `docs/research/no-fake-other-modules/loom-landing.md` (sections `landingshed` and `pairteardown`) and `docs/research/no-fake-other-modules/fabric-batten.md` (section `fabriccli`) for a stand-in D4 removes say it is done and name what replaced it.
A row of a stand-in D4 removes but keeps for named standing-fake or wiring tests says it is removed elsewhere and kept only for those tests, naming them.
A row of a standing fake D4 keeps stays, naming the tests it is kept for.
The `fakePRSessions` row of `loom-landing.md` is marked done, replaced by `prSessionWorld` over `tmuxrec`.

Rationale: The inventory is how a later sweep finds what is left; a removed stand-in left listed reads as open work.

### Added after Discussion (arbiter, 2026-12-19): D3's push-destination moves stand over the landed push tracking writes (F3)

Decision: D3's push-destination and record-push moves and D6's gitrepo push flow stand as written, and this task waits on no other run. fixture-pair-add-followup-603b7a has landed on main as 7fb00112a (gitrepo: write a push's tracking ref and upstream in process). That commit adds internal/gitrepo/trackingwrites.go and changes internal/gitrepo/pushdestination.go, push_test.go, push_destination_integration_test.go and ownbranch_integration_test.go. This run's branch holds that commit only once Finalize merges main. So the gitrepo card that moves the push-destination rules or folds those push tests first reads each of those files as 7fb00112a left it, with git show 7fb00112a:<path>. It moves only the choices that version still decides inline, keeps the in-process tracking-ref and upstream writes and their fallbacks to git out of the move, and leaves the push tests that commit added or changed to the push flow's fold on D7's terms. The Open risks bullet on this overlap is settled by this entry.

Rationale: The record's open risk asked whether to wait for that run or drop the move. The run has since landed, so there is nothing left to wait for and no depends_on to set: its entry is gone from the board. D3 already decides the move, and the board entry's method and touches list ask for it in internal/gitrepo. Dropping it would narrow D3 for an overlap that no longer exists.

### Added after Discussion (arbiter, 2026-12-19): D9's redundancy runs go ahead serially with no wait (F9)

Decision: D9's redundancy runs go ahead as D9 states, one package at a time and never two at once, and the report card waits on no other run. testtiming-redundancy-memory has landed on main as dea5cc256 (Bound testtiming -redundancy memory and run one at a time). That commit streams each coverage profile, keeps only the covered block indices, and has a -redundancy run take a machine-wide lock so that a second run on the same machine waits. This run's branch holds that fix only once Finalize merges main. Until then, D9's serial order is the bound on the report card's memory. The Open risks bullet on testtiming-redundancy-memory is settled by this entry.

Rationale: The record's open risk asked whether D9's runs wait for that fix. It has since landed and its entry is gone from the board, so there is nothing left to wait for and no depends_on to set. D9 already decides the serial order and puts one large run's growth on that bug. The runs here are of landingshed, pairteardown, fabriccli, fabriccore, fabricengine and gitrepo, each one alone, never the loomcli run that grew.

### Added after Discussion (parent, 2026-12-19): F10: per-file accounting at run time

Decision: Each cut card's per-file accounting comes at run time from the redundancy report, in the figures file's Deleted tests section, as D7 and D9 set; no card changes.

Rationale: Deletion goes per package from the report, never one card per test; the cards cannot list tests before the report runs.

### Added after Discussion (parent, 2026-12-19): F11: no second redundancy run

Decision: Drop the redundancy re-run from cut cards 20 to 23; D9's one run per package stands.

Rationale: Each redundancy run is costly in time and memory, and the kept rows and flows already carry the proof.

### Added after Discussion (arbiter, 2026-12-19): Card 21 (21-pairteardown-cut) step 3 deletes a fakeSubstrates test only once a row or the flow holds its rule

Decision: Card 21 (21-pairteardown-cut) step 3 deletes a fakeSubstrates test under the same rule as its step 1: only when a TestTeardownRules row (card 15, 15-pairteardown-rules), a kept pure function's table or a TestTeardown_EndedPairFlow step (card 16, 16-pairteardown-rig-flow) holds every check it makes. TestEndBeforeSessionDown (internal/pairteardown/sessiondown_test.go), which alone checks that the session-down end refuses a running unpaused run and spares the dobby, and TestRemovePair_ClearStray (internal/pairteardown/teardown_test.go), which alone checks when a stray directory is deleted, therefore stay over fakeSubstrates unless those rows and that flow hold all their checks, and fakeSubstrates keeps what they build on. Card 20 (20-landingshed-cut) step 1 already keeps a test whose rule no row or flow holds yet, such as the autorun_test.go, TestParentMergeTip and finalize_landingrecord_test.go tests no landingcore card moves. Each kept test is named in the figures file's Deleted tests part as kept, with its reason.

Rationale: The board entry's Done when says no rule is left untested and each sits in a table row or a kept flow, and its Method deletes only the narrow tests the rows and flows cover. The plan review's round 2 found that card 21 step 3 deletes these two tests unconditionally while card 15 moves no choice of theirs beyond settledForSessionDown and card 16's flow has neither step.

### Added after Discussion (parent, 2026-12-22): The change must cut test code: second deletion cards for landingshed, pairteardown, fabriccli and gitrepo

Decision: The operator said on 2026-12-22 that this task shall cut code, not add to it. The figures file shows the opposite: the packages' test lines rose, because D4, D7 and the arbiter's decision on card 21 (21-pairteardown-cut) keep an old test whenever a row or flow lacks any one check it makes. This decision replaces that keep rule. Cards 1 to 24 are done and stay as they are. Add new cards after card 24 (24-measure-after): one deletion card each for internal/landingshed, internal/pairteardown, internal/fabriccli and internal/gitrepo, then one card that measures the after figures again and updates docs/benchmarks/test-cut-landing-fabric.md. Each deletion card goes through every test the figures file lists as kept, and through the package's other old tests, by these rules. (1) A test whose rule a row or a flow step holds is deleted, also when it makes further checks of message wording, call order, call counts or one past finding. (2) When such a test alone checks a real outcome, such as lost work, a wrong ref, a wrong owner or a skipped refusal, that check moves into an existing row or flow step as a few lines, and the test is deleted. (3) A test stays only when neither is possible, such as a standing fake for GitHub or an LLM session; the figures file names it with its reason. (4) Tests this change added that repeat each other, a row and a flow step proving the same choice included, are folded to one. (5) Helpers, rigs and stand-ins nothing uses afterwards are deleted. The proof is that the test lines of the touched packages together, internal/landingcore included, are fewer than in the figures file's Before table; no percentage is set. No new redundancy run is made. No production behaviour changes, and no test is deleted whose rule would then be held nowhere.

Rationale: The task exists because the test code has outgrown the production code. The board entry says to delete the narrow tests that the rows and flows cover and the tests that pin wording or one past finding; it does not ask that every single check of an old test is repeated first. Moving the few checks that matter keeps its Done when, that no rule is left untested.

### Added after Discussion (parent, 2026-12-22): Cards 25 to 29 leave this plan: the second cut is a task of its own

Decision: This withdraws the entry of 2026-12-22 'The change must cut test code'. Weaver's recorded batches take no card added after its run began, and a reset would discard the 24 finished cards. Remove the cards 25 (25-landingshed-second-cut), 26 (26-pairteardown-second-cut), 27 (27-fabriccli-second-cut), 28 (28-gitrepo-second-cut) and 29 (29-measure-after-second-cut) from the plan, with their Card Index lines and every other mention of them, so that the plan holds exactly cards 1 to 24 again. Cards 1 to 24 are done and take no edit. D4, D7 and the entry on card 21 (21-pairteardown-cut) hold for this run as they did before. The second cut of the four packages is a board task of its own that starts when this one has landed, so neither the plan review nor Code-Review asks this run for it.

Rationale: The finished cards are kept, and the second cut follows at once as a task with the withdrawn cards' text as its body.

## Constraints

- `PATTERN-test-speed`, `PATTERN-test-isolation`, `PATTERN-test-only-code`, `PATTERN-test-stand-ins` and `PATTERN-refusal-way-forward` hold for every card.
- `PATTERN-fabric-core`: a fabric verb's rule lives in `fabriccore`, and `fabricengine` holds broad flows only.
- `PATTERN-landing`: `landingshed.ResolvePullRequest` stays landingshed's one PR resolver, and Finalize's lock and queue behaviour is unchanged.
- `PATTERN-file-length`: `internal/landingshed/finalize.go`, `internal/fabricengine/destroy.go` and `internal/fabricengine/pushclassified.go` stand on the ratchet in `cmd/lym/filelength_test.go`;
  a listed file that shrinks fails the test until its entry is lowered to the new length, or removed once the file is at 1000 lines or fewer, in the same change.
- `PATTERN-gitrepo-client-boundary`: `gitrepo`'s pure functions parse no git output beyond what `gitrepo` already parses.
- `envkit.LandingDeps` in `internal/testkit/envkit` builds a `landingshed.Deps` for other packages' tests; it keeps building, or changes with any `Deps` field this task changes.

## Auto-mode assumptions

No operator answered; the design's choices are the writer's picks, listed in the support log's question ledger.

## Open risks

- `fixture-pair-add-followup-603b7a`, at Code-Burler-Fix, edits `internal/gitrepo/pushdestination.go` and the push tests and adds a tracking-ref writer, while D3 moves the push-destination rules and D6 folds the push tests.
  Question for the parent: should this task wait for that run's landing through `depends_on`, which this run cannot set, or drop D3's push-destination move?
- `testtiming-redundancy-memory` (T6) is not landed: one redundancy run over `landingshed` or `gitrepo` may grow as the `loomcli` run did; the parent decides whether D9's runs wait for it.
- `cmd/lym/filelength_test.go` is also changed by `test-cut-shuttle` and `test-cut-webster`; the ratchet entries meet at merge.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - d11-kept-for-tests-stand-ins-marked-done (class consistency, severity MEDIUM, open in rounds 1, 2)
  - d8-d9-test-count-rises-before-deletions (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F6 (class decision, severity MEDIUM, open in rounds 1)
  - lock-flow-concurrency-counts-lowered (class consistency, severity MEDIUM, open in rounds 1)
  - planned-assertion-removals-without-measured-cause (class decision, severity MEDIUM, open in rounds 1)
  - pull-comments-cite-deleted-test (class consistency, severity MEDIUM, open in rounds 1)
  - remover-refused-read-early-return-untested (class scope, severity MEDIUM, open in rounds 1)
  - research-outcome-overstates-removed-standins (class consistency, severity MEDIUM, open in rounds 1)
  - tracking-ref-move-merge-conflict (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- Each rule D2 moves has tier0 table rows in `internal/landingcore` (new) whose expected values are literals, and `landingshed` calls the core for that choice.
- Review: `internal/landingcore` (new) imports only the standard library, its tier0 leaf import test passes, and `pattern/PATTERN-leaf-packages.md` has its section (D2, D10).
- Each rule D3 moves has tier0 rows in `fabriccore`, `pairteardown` or `gitrepo`, and the caller calls it.
- `internal/fabriccore` holds no single-case test beside a table of the same rule (D1).
- Review: each refusal and way forward moved into a core keeps its words, read from the diff (D2).
- No test file of the touched packages declares a stand-in D4 removes, bar one a kept standing-fake or wiring test builds on, and no new test uses a standing fake or such a kept stand-in (D4).
- Each of `landingshed`, `pairteardown`, `fabriccli` and `gitrepo` has one rig file and no other hub or repository builder bar those of kept tier2 tests, standing fakes and kept wiring tests (D5).
- The tier1 flows of D6 pass, each entering through the package's exported API or verbs, the `landingshed` flow over Deps from `newLandingDeps`, with `VerifyCommand`, `LandLocally` and the owner seams nil;
  `internal/gitrepo/parity_test.go`, `internal/gitrepo/gogit_test.go`, `internal/fabriccli/requiredseams_integration_test.go` and `pairteardown`'s tier2 test are kept and pass (D6).
- Review: no rule is left untested: each rule a deleted test proved has a row or a kept flow step, checked per deleted test file, and each standing-fake test D4 keeps is still present (D7).
- Each builder-call cap test of D7, `gitrepo`'s included, is tier0 and passes at the post-cut count; `fabricengine`'s cap is no higher than before (D7).
- Review: the change description states each package's test lines, top-level test functions and tier1 git calls before and after, as D8 sets, and any baseline rise with its reason (D8).
- Review: the change description quotes each package's `redundancy: <pkg> (<n> tests)` line as its D9 run printed it on stderr and names its candidate list; `docs/benchmarks/test-redundancy.md` is not edited (D9).
- Review: the inventory rows D11 names say done for each removed stand-in, say kept only for the named tests for each removed stand-in D4 keeps for them, and stay for each kept standing fake (D11).
- Review: `docs/overview.md`'s module tree has a `landingcore` row, and its `landingshed` row says the core decides.
- Review: the `doc.go` of each touched package describes its rig, flows and core rows, with no mention of a deleted fake.
- Every gate passes.

## Notes for the plan writer

- Batches: `landingcore` with `landingshed`'s moves first; then the other packages in parallel, each handed to its own subagent as the board entry asks; D9's serial report card before the deletion cards.
- `internal/fabricengine/broadrig_test.go` and `internal/fabricengine/builderbudget_test.go` are the models for D5 and D7.
- `internal/landingshed/finalize_integration_test.go` is the start of `landingshed`'s flow.
- `internal/fabriccli/hubtemplates_integration_test.go` holds the package's one shared template.
- `pattern/PATTERN-loom-core.md` sends `loomcli` deletions to `landingshed`'s tests; `landingcore`'s rows count as those.

## Rulings

<!-- lym:ruling parent-0c4da8 -->
- Ruled by parent on 2026-12-22, on finding F6: The removals stand: the approved plan asks for them, and D7 of the decision record deletes assertions on message wording and rules a row or flow covers; nothing is restored
<!-- /lym:ruling parent-0c4da8 -->
