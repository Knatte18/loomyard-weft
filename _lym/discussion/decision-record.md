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
- `internal/websterengine`: rule moves, one shared rig, broad flows, deletion of narrow tests, `fakeGit` and the `planindex` fakes.
- `internal/webstercli`: rule moves into the same core, one shared rig, broad flows, deletion of narrow tests.
- A builder-call cap test in each of the two packages.
- A new PATTERN entry for the split, its background file, and a `webstercore` section in the leaf-packages background.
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
- rebaseline after a handle binding moved a recorded hash;
- violation classification over whether a path is tracked or ignored;
- the CLI's outcome choices: `fabricSync`'s committed answer when its record fails, recover-batch's done, failed or running choice, validate's scope, the batch-pause refusal.

A function in `websterengine` or `webstercli` that is already pure and table-tested at tier0, such as batch ordering, partition, polling or `Classify`, stays where it is.

Rationale: The fabric method moves exactly the rules whose tests need git.

### D3 — No stand-in for git or another module

Decision: `fakeGit` in `internal/websterengine/gitfake_test.go` is deleted, and so are `fakeIndex` and `fakeDelta`, which stand in for `planindex`.
Every test that exercised a git or `planindex` behaviour through them is replaced by a `webstercore` row or a step of a broad flow over real git.
These stay, as `PATTERN-test-stand-ins` names them not stand-ins:
a clock, a sleeper and an id source;
the scripted master, starter and stopper behind `websterengine.MasterHandle`, an interface several modules fill;
the scripted verify and gate-fixer closures of the verify-gate and fixer tests, gate closures many modules fill.
Each such script scripts outcomes of the seam only, never the answer of one particular module that fills it.
After the cut no tier0 test leaves the engine geometry's `Git` field nil, since a nil `Git` runs real git.

Rationale: `PATTERN-test-stand-ins` holds git real and forbids a hand-written stand-in for one repository module;
`fakeGit` and the `planindex` fakes predate the rule and are what keeps most of the tier0 engine tests narrow.
The seam scripts fall under its exemption for an interface many modules fill.

### D4 — One shared rig per package

Decision: Each package gets one rig file, `internal/websterengine/broadrig_test.go` (new) and `internal/webstercli/broadrig_test.go` (new).
The rig copies a hub template built once per test binary through `internal/hubforge`, seeds a plan and run state through the real writers,
and holds the package's assertion helpers.
Since `internal/hubforge` imports `internal/websterengine`, the engine's rig and flows live in the external test package `websterengine_test`.
It replaces every hub, scratch-repository and seed fixture builder of its package, bar those of the kept tier2 and tier3 tests.
A helper nothing uses after the cut is deleted.

Rationale: The packages carry several near-parallel fixtures built from the same pieces;
one rig per package is the fabric method's second step.

### D5 — Broad flows of the engine

Decision: `internal/websterengine` keeps a few tier1 flow tests, each one family run end to end through the package's exported API over a rig hub, with `t.Run` steps:

- the batch bracket: begin, record, recover and accept-audit, with suspect evidence and the uncommitted-paths prompt;
- the verify gate: dirty tree, clean pass, a parent merge above the fix base, an earlier pre-fix head, the geometry hold;
- reset and archive, with their refusals reached through real state;
- the run level: a run driven through its `MasterHandle` seam with a scripted master, across its batches and its gate;
- a parent merge between the fork commit and record-batch that must not wedge the run.

A new git effect extends its family's flow, never a test of its own.
A flow asserts outcomes the API returns and the repository state it leaves, never the text of a message.

Rationale: The flows prove that reads, core choices and effects wire together; the rows prove each choice.
The parent-merge wedge stays because it broke before and a wedged run is a corrupted run state.

### D6 — Broad flows of the CLI

Decision: `internal/webstercli` keeps a few tier1 flow tests entering through the `lym webster` cobra verbs over its rig hub:

- the bracket verbs: begin-batch, record-batch, recover-batch, accept-audit, fix-plan and fix-verify, with the secret-path guard;
- reset: host and tented, the pair's own branch only, planted links refused, the records push;
- wiring and pre-run: standalone, a wrongly entered hub, a stale stamp, `fabricSync` at several path depths;
- the `verify` verb against real shell processes, folded from its own scratch repository onto the rig.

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
and its tier1 git calls, before and after, each from a whole-package tier1 `lym gate test` run, read as `git_calls` from `lym gate report`'s `package_costs` newest cost.
The before run is made on the tree before the first card edits a test of the package, and the description names each run's count of tests run as evidence it reached the whole package.
For `internal/webstercore` (new) it gives the after figures alone, since the package is new, and states its tier1 git calls as none, its tests being tier0.
It gives no wall-second target.
Neither package has a tier1 baseline today, so the gate judges a tier1 run against the package's tier2 baseline (`PATTERN-test-speed`).
When the gate reports a cost finding for a package, the change raises it with `lym gate baseline raise <package> --reason <why>` and names the rise and its reason in the description.

Rationale: The board entry asks for these figures; `PATTERN-test-speed` states a cost aim in counts from `lym gate report`.
`lym gate report` on 2026-12-19 showed no tier1 baseline for either package: tier1 newest `git_calls` 1936 for `websterengine` and 2149 for `webstercli`, tier2 baselines 1870 and 2322.
Both figures of a pair come from the same kind of run, so a landing between them shows in neither alone.

### D10 — A PATTERN entry for the split

Decision: `PATTERN-webster-core` is added, with its background file `pattern/PATTERN-webster-core.md` (new) modelled on `pattern/PATTERN-loom-core.md`:
the core's contract (D1), the packages' reads, effects and flows (D5, D6), no stand-in for git or a module (D3), and the cap (D8).
`pattern/PATTERN-leaf-packages.md` gains a `webstercore` section with its closed import set.
The leaf-packages entry line does not change.

Rationale: The fabric and loom splits each carry an entry so the next change keeps rules out of the git-reading packages.

### D11 — Refresh the redundancy report

Decision: Once the cut is done, `go run ./cmd/testtiming -redundancy` with `-pkg` naming `internal/websterengine`, `internal/webstercli` and `internal/webstercore` (new) rewrites their sections of `docs/benchmarks/test-redundancy.md`.

Rationale: The report names tests of both packages, among them kept candidates the cut deletes; `PATTERN-test-speed` has a `-pkg` run rewrite only its own packages' sections.

## Constraints

- `PATTERN-test-speed`: each test opens with `tiergate.Require` at the lowest tier its real modules run in; core rows are tier0, flows tier1; tests call `t.Parallel` unless they touch process-global state.
- `PATTERN-test-isolation`: test packages use `internal/testkit/testmain#Main` and hermetic git; hub fixtures come from `hubforge`.
- `PATTERN-test-only-code`: a production function only deleted tests called is deleted or reached from a `main` package; test helpers live in `_test.go` files.
- `PATTERN-file-length`: no production file passes 1000 lines; `internal/websterengine/recoverbatch.go` and `internal/websterengine/runlevel.go` stand above it on the ratchet, so each may only shrink.
- `PATTERN-refusal-way-forward`: a refusal moved into the core still names its way forward.
- The exported API that `internal/testkit/shedfake` and `internal/testkit/envkit` use from `websterengine` stays, or those kits change with it.

## Auto-mode assumptions

- The picks of D1, D3 and D10 were made without the operator; the support log's question ledger gives each rationale.
- Real-git flows in place of `fakeGit` tests keep each package within its time budget; D9 handles a cost rise.

## Open risks

- `baseline-stale-branch` changes `internal/webstercli/verify.go`; a rule move there may meet its change at merge.
- Several `test-cut` tasks in Discussion may each add a PATTERN entry; together they may near the overview's headroom line, which the plan gate checks.

## Acceptance criteria

- Each moved rule of D1 and D2 has tier0 table rows in `internal/webstercore` (new) whose expected values are literals, and `websterengine` or `webstercli` calls the core function for that choice.
- Review: `internal/webstercore` (new) imports only the standard library (D1).
- The kept flows of D5 and D6 and the kept tests pass, and no kept test's expected value changes.
- Review: each refusal and way forward moved into `webstercore` keeps its words, read from the diff (D1).
- No test file of `internal/websterengine` or `internal/webstercli` declares a hand-written implementation of the engine's `Git` interface or a stand-in for `planindex`, and no tier0 test leaves the engine geometry's `Git` field nil (D3).
- Each of the two packages has one rig file, and no other fixture builder of a hub or scratch repository bar those of the kept tier2 and tier3 tests (D4).
- The engine's tier1 flows of D5 pass, the parent-merge wedge among them; each flow enters through the exported API.
- The CLI's tier1 flows of D6 pass through the cobra verbs; the verify-parity test, the tier2 tmux test and the tier3 smoke tests are kept.
- Review: no rule is left untested: each rule a deleted test proved has a `webstercore` row or a kept flow step, checked per deleted test file (D7).
- Each builder-call cap test of D8 is tier0 and passes at the post-cut count.
- The change description states each package's test lines, top-level test functions and tier1 git calls before and after, with the runs' test counts, as D9 sets, and any baseline rise with its reason.
- Review: `docs/benchmarks/test-redundancy.md` holds sections for the three packages that name no deleted test (D11).
- Review: `pattern/PATTERN-webster-core.md` (new) and the `webstercore` section of `pattern/PATTERN-leaf-packages.md` state what D10 names, and the `PATTERN.md` line matches the `## PATTERN changes` bullet.
- Review: the `doc.go` of each touched package describes its rig, flows and core rows, with no mention of the deleted fakes.
- Every gate passes.

## PATTERN changes

- `PATTERN-webster-core` — adds: Deciding a webster verb: rules in `webstercore` over read facts, as tier0 rows; `websterengine` and `webstercli` keep reads and effects, tested by broad flows over real git. (test) — [background](pattern/PATTERN-webster-core.md)

## Notes for the plan writer

- Batches: first the core with the engine's rule moves, then the engine's cut and the CLI's cut in parallel, each package handed to its own subagent as the board entry asks.
- `internal/fabricengine/broadrig_test.go` and `internal/loomcli/builderbudget_test.go` are the models for D4 and D8.
- D9's before runs and line counts belong in the first card, before any card edits a test.
- `internal/websterengine/config_test.go` carries a `//lym:seam` marker that D7's last sentence covers.
