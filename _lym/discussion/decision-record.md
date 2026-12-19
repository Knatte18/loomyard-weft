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
- the landing queue: leader, batch take, late arrival, bisection prefix verdicts, the culprit and the alone cases, as `PATTERN-landing` states them;
- the gate and fixer choices: flaky pass, fix cap, batch wait, narrowing trust, fixer acceptance and fix review outcome;
- owner, recheck, pre-verify and hand-off choices;
- PR review's wait and session outcomes over the PR state and session facts read;
- the parent guard, pre-merge and guarded-row choices;
- ahead-align's run decisions.

A function already pure and table-tested at tier0 in `landingshed` stays where it is.
`landingshed.ResolvePullRequest` stays in `landingshed`, as `PATTERN-landing` names it landingshed's one resolver.

Rationale: The landing tests are narrow because Finalize decides inside code that reads through seams.
A leaf package makes "no I/O" checkable by its imports, as `fabriccore`, `loomcore` and `gatecore` do, and `internal/landingshed/finalize.go` stands above the file-length cap.

### D3 — Where the other packages' rules go

Decision:

- `internal/fabriccli`: a rule that decides a fabric verb's outcome, such as an anchor change choice now proved through `anchorFake`'s fabric seams, or remove's and reconcile-for-remove's choices, moves into `internal/fabriccore` with a row, as `PATTERN-fabric-core` requires.
  A choice of the CLI alone, such as the role guard, the envelope and the merged-PR and open-PR-head reads, stays a pure function in `fabriccli` with its table.
- `internal/fabricengine`: a rule still decided in engine code and held only by a broad flow moves into `internal/fabriccore` with a row; the plan maps the engine files that have no core counterpart.
- `internal/pairteardown`: the order and choices of `Teardown` over what it read (skip, cancel, claim, busy, sandbox clear, removal, origin seams) become pure functions in `pairteardown` with table rows; the pure functions it already has stay.
- `internal/gitrepo`: the push-remote choice and tracking ref of the push destination over config values, the record-skip and keep-newer rules, the push error classifiers and the push round's outcome mapping become pure functions in `gitrepo` with tier0 rows.

Rationale: The board entry allows a core beside a package or pure functions in it.
Only fabric has a core whose pattern claims its rules; `pairteardown` and `gitrepo` have too few rules to warrant a package.

### D4 — Stand-ins: removed where a real module can stand, kept where none can

Decision: A hand-written stand-in of a repository module that a real module over a hub can replace is deleted once its tests are rows or flow steps:
`landingshed`'s git closures, `recordingParentMerger`, `fakeVerifyTree`, the always-alive `parentlock.Store` and the scripted resolvers on their non-conflict paths;
`pairteardown`'s `fakeSubstrates`, `runFakes`, `removeRecorder` and `recordingRemover`;
`fabriccli`'s `anchorFake` seams for fabric, cwd, board and lock reads.
A stand-in for something only an LLM session or GitHub can answer stays as a standing fake for its existing tests:
`landingshed`'s `fakeFixerSeats`, `fakePRSessions`, `shedfake.MergeShuttle`, `fakePullRequestAPI` and the conflict paths of its resolvers;
`pairteardown`'s `closeRecordingAPI`;
`fabriccli`'s `anchorFake` seams for reed, dobbies, hibernation, relay and gates.
A removed stand-in that a kept standing-fake test builds on stays, for that test alone, such as the git closures and `recordingParentMerger` under the fixer, PR and conflict tests of `finalize_gate_test.go`, `fixerrun_test.go`, `finalize_pr_test.go` and `prreview_wait_test.go`, and `fakeSubstrates` under `teardown_test.go`'s pull-request close.
No new test uses a standing fake or a stand-in kept this way.
A choice those tests reach becomes a D2 or D3 row, so the standing fake keeps only the wiring.
Recorded git output, a clock, a sleeper and an id source stay, as `PATTERN-test-stand-ins` names them no stand-in of a module.

Rationale: `PATTERN-test-stand-ins` forbids a stand-in for a repository module and keeps existing ones as standing fakes until a sweep removes them; no LLM or GitHub stand-in that the rule admits exists yet.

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

- `landingshed`: a local landing alone (Finalize's merge, gate pass, guarded fast-forward, ledger landing);
  a queue batch of a leader and one joined member that both pass, landing as one prefix, the member's entry written through landingshed's queue writer with an owner naming the test process, which `parentlock.ProcessAlive` reads as live;
  the verify gate narrowed to the diff over real `verifytree`.
  A failing member, bisection and the culprit are D2 rows, since a culprit runs its fixer seat.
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
A queue member's liveness is `parentlock.ProcessAlive` over the owner's pid and start time (`internal/parentlock/store.go`), so a member owned by the test process is live without a second Finalize.

### D7 — Which narrow tests go, and the builder caps

Decision: A test is deleted when a row or a kept flow covers its rule, when it re-checks a rule a lower package tests, when it pins the wording of a message, refusal, help or template, or when it pins one past finding a row or flow now covers.
A test D4 keeps as a standing fake is not deleted while no flow can reach its wiring.
A row asserts which refusal or choice a rule returns, such as its kind and the verb its way forward names, not its whole text.
A test whose rule no row or flow holds yet is not deleted until one does.
Deletion goes by the redundancy report, one card per package (D9).
`internal/landingshed/builderbudget_test.go` (new), `internal/pairteardown/builderbudget_test.go` (new) and `internal/fabriccli/builderbudget_test.go` (new) are tier0 tests over `scankit.RequireFixtureBuilderCap`, each capping its package's call sites at the count measured after the cut;
`internal/fabricengine/builderbudget_test.go`'s cap is lowered to its post-cut count.
`gitrepo` takes no cap, since its builders are its own and the helper counts only `hubforge` and `gitkit` calls.
Guard tests stay: `internal/pairteardown/teardown_enforcement_test.go` and the source scans of `gitrepo` and `fabricengine`.

Rationale: The board entry's "No rule is left untested" bounds the cut; wording is held by review.
`PATTERN-loom-core` records that one-run cuts regrew, which a cap stops.

### D8 — Measure and state the figures

Decision: The change description gives, for each touched package:
the lines of its `_test.go` files and its top-level test functions, before on the merge base and after on the change;
and its tier1 git calls before and after, each from a whole-package `lym gate test --no-carry --tier 1 <package>` call, read as `git_calls` from `lym gate report --slug test-cut-landing-fabric`'s `package_costs` right after that call, with the call's test count and start time beside the figure.
The before calls run before the first card edits a test of the package.
For `internal/landingcore` (new) it gives after figures alone and states tier1 git calls as none; for `internal/fabriccore`, whose tests are tier0, it states tier1 git calls as none.
It gives no wall-second target.
A package the gate finds past its cost baseline is raised with `lym gate baseline raise <package> --reason <why>`, named with its reason in the description.

Rationale: The board entry asks for these figures; `PATTERN-test-speed` states a cost aim in counts from `lym gate report`, and `--no-carry` makes the call record its costs.
On 2026-12-19 `lym gate report` showed tier2 baselines and no tier1 baseline for the git-running packages, so the gate judges a tier1 run against the tier2 baseline, and new flows may raise a cost finding.

### D9 — The redundancy report, one package at a time

Decision: Every redundancy run of this task is `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-landing-fabric-<package base name>.md`, adding `tier2` when the package holds tier2 tests: one run and one file per package.
The runs go one after another in one card of an early batch, after the D2 and D3 rows and flows exist and before the deletion cards; no two overlap, and the deletion cards read the saved files.
The files are not committed; the change description quotes each package's `redundancy: <pkg> (<n> tests)` stderr line and names its candidate list.

Rationale: The board entry sets the command.
A `-pkg` run into an existing `-out` file splices into it and refuses a tag set other than the file's header (`requireSameTags` in `cmd/testtiming`), so a shared file would refuse the tier2 run of `pairteardown`.
Running one at a time keeps two runs from adding up; one large run's growth is the open bug `testtiming-redundancy-memory`'s to fix.

### D10 — A `landingcore` leaf section, no PATTERN entry

Decision: `pattern/PATTERN-leaf-packages.md` gains a `landingcore` section with its closed import set, the standard library alone, and `internal/landingcore` (new) gets a leaf import test like `fabriccore`'s.
This task adds and changes no PATTERN entry.

Rationale: The leaf-packages background gives each leaf a section; the parent ruled for the sibling test-cut runs that the method stays in `PATTERN-test-speed` and needs no entry of its own.

### D11 — The stand-in inventory follows the cut

Decision: The rows of `docs/research/no-fake-other-modules/loom-landing.md` (sections `landingshed` and `pairteardown`) and `docs/research/no-fake-other-modules/fabric-batten.md` (section `fabriccli`) for a stand-in D4 removes say it is done and name what replaced it; a row of a standing fake D4 keeps stays, naming the tests it is kept for.

Rationale: The inventory is how a later sweep finds what is left; a removed stand-in left listed reads as open work.

## Constraints

- `PATTERN-test-speed`, `PATTERN-test-isolation`, `PATTERN-test-only-code`, `PATTERN-test-stand-ins` and `PATTERN-refusal-way-forward` hold for every card.
- `PATTERN-fabric-core`: a fabric verb's rule lives in `fabriccore`, and `fabricengine` holds broad flows only.
- `PATTERN-landing`: `landingshed.ResolvePullRequest` stays landingshed's one PR resolver, and Finalize's lock and queue behaviour is unchanged.
- `PATTERN-file-length`: `internal/landingshed/finalize.go`, `internal/fabricengine/destroy.go` and `internal/fabricengine/pushclassified.go` stand on the ratchet in `cmd/lym/filelength_test.go`;
  a listed file that shrinks fails the test until its entry is lowered to the new length, or removed once the file is at 1000 lines or fewer, in the same change.
- `PATTERN-gitrepo-client-boundary`: `gitrepo`'s pure functions parse no git output beyond what `gitrepo` already parses.
- `envkit.LandingDeps` in `internal/testkit/envkit` builds a `landingshed.Deps` for other packages' tests; it keeps building, or changes with any `Deps` field this task changes.

## Auto-mode assumptions

- D6's batch flow: a queue entry written through landingshed's own writer, whose owner names the test process, is taken into the leader's batch like a live run's entry; the plan confirms it against the queue writer before the flow card.

## Open risks

- `fixture-pair-add-followup-603b7a`, at Code-Burler-Fix, edits `internal/gitrepo/pushdestination.go` and the push tests and adds a tracking-ref writer, while D3 moves the push-destination rules and D6 folds the push tests.
  Question for the parent: should this task wait for that run's landing through `depends_on`, which this run cannot set, or drop D3's push-destination move?
- `testtiming-redundancy-memory` (T6) is not landed: one redundancy run over `landingshed` or `gitrepo` may grow as the `loomcli` run did; the parent decides whether D9's runs wait for it.
- `cmd/lym/filelength_test.go` is also changed by `test-cut-shuttle` and `test-cut-webster`; the ratchet entries meet at merge.

## Acceptance criteria

- Each rule D2 moves has tier0 table rows in `internal/landingcore` (new) whose expected values are literals, and `landingshed` calls the core for that choice.
- Review: `internal/landingcore` (new) imports only the standard library, its tier0 leaf import test passes, and `pattern/PATTERN-leaf-packages.md` has its section (D2, D10).
- Each rule D3 moves has tier0 rows in `fabriccore`, `pairteardown` or `gitrepo`, and the caller calls it.
- `internal/fabriccore` holds no single-case test beside a table of the same rule (D1).
- Review: each refusal and way forward moved into a core keeps its words, read from the diff (D2).
- No test file of the touched packages declares a stand-in D4 removes, bar one a kept standing-fake test builds on, and no new test uses a standing fake or such a kept stand-in (D4).
- Each of `landingshed`, `pairteardown`, `fabriccli` and `gitrepo` has one rig file and no other hub or repository builder bar those of kept tier2 tests and standing fakes (D5).
- The tier1 flows of D6 pass, each entering through the package's exported API or verbs, the `landingshed` batch flow landing both members as one prefix;
  `internal/gitrepo/parity_test.go`, `internal/gitrepo/gogit_test.go`, `internal/fabriccli/requiredseams_integration_test.go` and `pairteardown`'s tier2 test are kept and pass (D6).
- Review: no rule is left untested: each rule a deleted test proved has a row or a kept flow step, checked per deleted test file, and each standing-fake test D4 keeps is still present (D7).
- Each builder-call cap test of D7 is tier0 and passes at the post-cut count; `fabricengine`'s cap is no higher than before (D7).
- Review: the change description states each package's test lines, top-level test functions and tier1 git calls before and after, as D8 sets, and any baseline rise with its reason (D8).
- Review: the change description quotes each package's `redundancy: <pkg> (<n> tests)` line from its own D9 scratch file and names its candidate list; `docs/benchmarks/test-redundancy.md` is not edited (D9).
- Review: the inventory rows D11 names say done for each removed stand-in and stay for each kept one (D11).
- Review: `docs/overview.md`'s module tree has a `landingcore` row, and its `landingshed` row says the core decides.
- Review: the `doc.go` of each touched package describes its rig, flows and core rows, with no mention of a deleted fake.
- Every gate passes.

## Notes for the plan writer

- Batches: `landingcore` with `landingshed`'s moves first; then the other packages in parallel, each handed to its own subagent as the board entry asks; D9's serial report card before the deletion cards.
- `internal/fabricengine/broadrig_test.go` and `internal/fabricengine/builderbudget_test.go` are the models for D5 and D7.
- `internal/landingshed/finalize_integration_test.go` and `internal/landingshed/verifygate_integration_test.go` are the start of `landingshed`'s flows.
- `internal/fabriccli/hubtemplates_integration_test.go` holds the package's one shared template.
- `pattern/PATTERN-loom-core.md` sends `loomcli` deletions to `landingshed`'s tests; `landingcore`'s rows count as those.
