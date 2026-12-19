# Decision record — test-cut-gate-report

## Goal

Cut the tests of `internal/gatecli` and `internal/reportengine` to table tests of pure rules and a few broad flows,
following the fabric engine's cut (commits `836cd4121`, `762fdbfba`, `42172d7c2`, `1031baff2`, `de651725f`).
Each package keeps every rule tested, in a table row or a kept flow, and loses the narrow tests those cover,
the tests that re-check a lower package's rule, and the tests that pin wording or one past finding.

## Scope

In:

- `internal/gatecli/` and `internal/reportengine/`: their test files, test helpers and test fixtures.
- `internal/gatecore/`: a pure function and its table rows for each non-farm `gatecli` rule D2 moves, and rows added to its existing tests.
- Production code of `internal/gatecli/` only where D2 extracts a rule, with no change of behaviour.
- Text that names a test, helper or fixture the cut removes (D8).

Out:

- `internal/reportcli/`, `internal/gaterun/`, `internal/gateslot/`, `internal/gatefixer/` and every package under `lymnet/`.
- Any change of what a gate call, a farm route or a report does.
- `docs/benchmarks/test-redundancy.md`, which the per-task redundancy run leaves alone (D6).

## Decisions

### D1 — Each package is cut on its own; `internal/reportengine` only folds

`internal/reportengine` moves no rule: its builders already compute over its own `Reader` seam,
and every test drives them at `tier0` through the in-memory fake in `internal/reportengine/fake_test.go`.
Its cut folds tests (D4) and deletes what D5 lists.
`internal/gatecli` takes the whole method: rule moves (D2), one rig (D3), flows (D4) and the deletions of D5.
Rationale: the entry allows a package that needs no rule move to fold only, and the exploration found no rule in `internal/reportengine` proven through a real file, git or another module.

### D2 — A `gatecli` rule a tier1 test proves goes to a table row; farm rules stay in `gatecli`

Most `gatecli` decisions already sit in pure functions with `tier0` tests:
the scope, green-reuse, marked-scope, tier-run and detached-call rules in `internal/gatecore/`,
the farm route rules in `lymnet/farmcore/`, and `gatecli`'s own pure farm helpers such as `farmRerunCause` in `internal/gatecli/farmroute.go`.
For each decision a `tier1` test proves through a real hub, git, `go test` run or farm:

- When an existing test already holds the decision as a row, the tier1 step or subtest that re-proves it goes, and a case the table lacks becomes a row of that test.
- A non-farm decision no table holds moves out of its `gatecli` function into an exported pure function in `internal/gatecore/`,
  taking a fact struct of plain values `gatecore` declares and returning a value of `gatecore`'s own type;
  the `gatecli` function keeps its reads and effects and acts on that value.
  Its cases are rows of the existing `gatecore` test of its concern; a new top-level `gatecore` test comes only where no test of the concern exists,
  with `lym gate baseline raise internal/gatecore --reason <why>` and the test named in the change description.
- A farm decision no table holds moves into an unexported pure function in `internal/gatecli/`, in a new file, beside `farmRerunCause`, with rows in a `tier0` table there.

The families the exploration found:

- Farm fallback outcome: the placement machine and cause, the record outcome, the rerun cause, the carried tool-skip handling and the budget rerun
  that the rows of `TestFallbacksOverAScriptedFarm` assert, together with the translation of a `farmcore` bar into a cause,
  become rows of a `tier0` table over `gatecli`'s farm helpers.
- Peer stay-here reasons: the `stayWithNoFarm` subtests of `TestPeerLinkDecidesWhichRunsReachAFarm` that assert `farmcore`'s peer choice
  (not approved, no approval, an SSH destination matching none or two peers) go under D5, since `farmcore`'s own peer-choice table holds that answer;
  the case of the farm switch turned off stays a step of the peer flow.
  `choosePeerFarm` reads the machine's peer record, so it is no `tier0` row's subject.
- Scope forms: each step of `TestGateTest_ScopeFlows` that proves a `gatecore` scope, marked-scope, carry or refusal decision is covered by, or becomes, a row of that `gatecore` function's test.
- Red-first judging: the judging cases of `TestGateRedFirst` become rows of the `TestJudgeRedFirst` tables in `internal/gatecli/redfirst_test.go`.
- Package budget: the finding and notice corners of `TestGateTest_PackageBudget` and of the budget integration tests become rows of `TestBudgetJudgment`.

Bound: an extraction changes no behaviour;
`internal/gatecore/` stays as `PATTERN-leaf-packages` defines it, standard library only and no farm decision;
no file under `lymnet/` changes, so a peer-choice or route case `farmcore`'s tables lack is filed as a board note in the `test-cut` project, never copied into `gatecli` or `gatecore`.
Rationale: the fabric method; `gatecore` is the core package beside `gatecli` for decisions outside the farm, and `gatecli` already keeps its farm decisions as pure helpers.

### D3 — One shared rig per package

- `internal/gatecli`: one support file, `internal/gatecli/rig_test.go` (new), holds the hub builder, module seeding, gate config writing and step runner
  that test files now each rebuild, such as `scopesHub` and `detachRig`.
  The live farm rig in `internal/gatecli/farmrun_integration_linux_test.go` stays a Linux-only file and builds on the shared rig;
  the farm helpers in `internal/gatecli/farm_integration_linux_test.go` move into it.
- `internal/reportengine`: `internal/reportengine/fake_test.go` stays the rig and gains one shared history builder for the runs, wakes, rounds, weeks and timing tests, which each rebuild a similar world.

Bound: a rig folds standing helpers and adds no new kind of stand-in; a support file holds no test function and names no tier;
a `tier0` test calls none of the rig's helpers that start git, a hub or `lym`, which the `tier0` purity scan cannot see through a support file, so review checks it.
Rationale: the exploration found the seed-a-repo, config and step helpers repeated across `gatecli`'s test files.

### D4 — Flows and tables after the cut

`internal/gatecli`, `tier1`, over the rig of D3:

- Kept flows: `TestGateTest_LiveFlowsOverOneHub`, `TestGateTest_ScopeFlows`, `TestGateTest_FailureAndObserverFlows`,
  the detached front life cycle, the red-first run per language (Go, .NET, Python, TypeScript), the .NET fixture and JUnit contract runs,
  and the Linux memory-cap and spawn tests, each cut to the steps that prove wiring D2's rows cannot.
- A narrow `tier1` test becomes a step of a kept flow, or goes when a row of D2 covers its rule.
- Farm, Linux only: the listener life cycle, one live farm's lease flow and the worktree flow stay, with the attempt and modules rows inside them;
  the peer link and the own-user runner merge into one flow when they share a rig;
  `TestFarmPair` and `TestFarmListenAuthenticatesTheFarm` stay; the Python and .NET farm fixture runs stay;
  `TestFallbacksOverAScriptedFarm` keeps one flow over a scripted farm once its rows move (D2).

`internal/gatecli`, `tier0`: the narrow tests fold into one table per concern:
the CLI refusals of `internal/gatecli/cli_test.go`; the target list and path tests into `internal/gatecli/testtargets_test.go`;
the TRX, JUnit and VSTest readers into one reader table; the `TestPlace*` tests of `internal/gatecli/farmchoice_test.go` into one placement table;
the listener-leaser and listener-config tests of `internal/gatecli/farm_test.go` into one table;
and the one-assert tests, such as those of `internal/gatecli/emptytier_test.go` and `internal/gatecli/hostload_test.go`, into the table of their concern, or they go under D5.

`internal/reportengine`, `tier0`: one `Compute` test per report over the shared rig.
The three cost tests become one; the two fixer tests become one; the archived-record decoders become one table;
the narrow tests beside the rounds table become its rows; the read-count tests of runs, landings and timing become one test of the reads each report makes;
the rows of `TestComputeTiming` that reach the same branch with the same outcome as another row go.

A step keeps exactly its `//lym:only` marker keys: a step moves only into a test whose marker names the same keys, or none when it had none,
so no check leaves the task gates and no live-farm step enters them.
A flow asserts outcomes the package exports or records, never an unexported field.
Rationale: the fabric method; one flow per shape of use proves the wiring the rows of D2 leave out.

### D5 — What the cut deletes and keeps

Deleted:

- A narrow test whose rule a row of D2 or a test of D4 covers:
  the kept test asserts the same outcome over a case that reaches the same branch; otherwise the case becomes a row of the kept test.
  `internal/gatecli/strandrig_test.go`'s test of the production `newStrandRig` is judged this way like any other.
- An assertion that re-checks a lower package's own answer, such as a `gatecore` or `lymnet/farmcore` rule,
  `gateslot`'s config, `impactset`'s tiers or the language table's kinds; the `gatecli` decision over that answer stays tested.
- A test that pins static wording of a notice, refusal or markdown heading, such as `TestNoSeamWayForward_NamesTheRecordTheParentAddsUnderTheGatesTitle`,
  `TestGateLoadRefusal_NamesTheStepAndTheWayForward` and the fixed strings `TestRenderTimingMarkdown` and `TestRenderMarkdown` assert;
  an assertion on a value Go fills into the text, such as a verb, a key name, a user, a duration or a count, moves to a row or flow.
- A test that exists for one past finding, unless its case broke before or guards something critical and no kept test catches its break, in which case it becomes a row.
- Every helper, wrapper and fixture nothing reads after the cut.

Kept:

- `internal/reportengine/seam_enforcement_test.go`.
- `TestFarmPair`'s refusal of an SSH destination whose user is not the farm user, the rule `PATTERN-gate-farm` names `gatecli`'s tests as holding,
  asserted on the refusal and on the users Go fills into it.
- Every `//lym:only` marker on a kept test, so live-farm flows still name `finalize` as `PATTERN-test-speed` says, and the .NET fixture run still names `upkeep`.
- A case that guards something critical, one whose break lands wrong code, loses data, or corrupts a record or run state, keeps a row or stays asserted by a kept test.

A test carrying `//testtiming:keep` is judged like any other; its marker goes with it when it goes.
Rationale: the entry's method and the test-economy rule.

### D6 — Deletion works from the redundancy report, one card per package

The plan gives the deletion of narrow tests one card per package, never one card per test, and writes cards only for D2's moves and rows, D3's rigs and D4's flows and tables.
The deletion card works from the candidates of `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-gate-report.md`.
Neither package holds a `tier2` test, so the tags add no `tier2`:
the one `tiergate.Require(t, 2)` in `internal/gatecli/scope_test.go` sits in a fixture source string, and every test there names `tier0`.
The file is not committed, and `docs/benchmarks/test-redundancy.md` is not touched.
A candidate the report lists outside the removable set, or in the "no coverage" list, is judged by hand against D5, including whether it makes git run module code.
Rationale: the entry's deletion paragraphs (operator, 2026-12-19).

### D7 — The change description states each package's figures before and after

For each package the change description gives, before and after:
the test lines (`wc -l` over the package's `*_test.go`), the count of top-level test functions other than `TestMain`,
and the `tier1` git calls and processes from the `latest` entry of the package's `tier: 1` row of `lym gate report --slug test-cut-gate-report`'s `package_costs`.
The before figures are the merge base's lines and counts, and the costs read right after a passing `lym gate test --tier 1 --no-carry --host local ./internal/gatecli` call before the run's first change to the package;
the after figures are read right after the same call run once the last card is done.
A failed call is run again, and its figures are read only once one passes.
The evidence that a call measured the package is its `tier_runs` entry in `lym gate report --slug test-cut-gate-report`, with the call's `call_id`, `tier: 1` and host,
and the package's `latest` entry whose `measured` time falls in the same second as that run's `start`.
`internal/reportengine` holds no `tier1` test before or after, so its `tier1` figures are stated as none, with that reason.
Rationale: the entry's done-when; `PATTERN-test-speed` states a cheaper-test aim in counts, never seconds, and the Constraints table shows no `tier1` baseline to read instead.

### D8 — Text that names a removed test follows the cut

A comment, `doc.go` paragraph or `pattern/*.md` background that names a test, helper or fixture the cut removes is updated to name what replaced it, or drops the name.
A background's edit changes no PATTERN entry line.
Reports under `docs/research/` and `docs/benchmarks/` are measurement reports and stay as they are.
Rationale: a name left pointing at a deleted test misleads the next reader.

## Constraints

- Discussion-time snapshot at base `ee8554667`, 2026-12-19, for scale; D7's measurements are the figures the change states:

  | Package | Test lines | Top-level tests, `TestMain` left out | `tier1` baseline |
  |---|---|---|---|
  | `internal/gatecli` | 25301 | 212 | none |
  | `internal/reportengine` | 6294 | 29 | none; no `tier1` test |

  Lines and tests from `wc -l` and `grep '^func Test'` over each package's `*_test.go`;
  baselines from `lym gate report`'s `package_costs`, which held no counts for `internal/gatecli` in any tier.
- `PATTERN-test-speed`: every test opens with its `tiergate.Require`; a behaviour is tested at the lowest tier its real modules run in;
  neither cut package's test count or cost baseline is raised, and `internal/gatecore`'s count rises only as D2 allows.
- `PATTERN-leaf-packages`: `internal/gatecore` keeps its standard-library-only imports and holds no farm decision (D2).
- `PATTERN-test-stand-ins`: the `internal/reportengine` fake stands in for the package's own `Reader` seam over hand-built records, which the pattern admits.
- `PATTERN-test-only-code`: a pure function D2 moves is called by production; a helper nothing calls after the cut goes (D5).
- `PATTERN-file-length`: a new production file stays within 1000 lines, and no production file of either package grows.

## Auto-mode assumptions

- D1, D2's split of rule homes between `internal/gatecore/` and `internal/gatecli/`, and D4's merge of the peer-link and own-user flows were auto-picks; the question ledger gives each.

## Open risks

- `farm-keep-runs-on-septim`, in Darn-Write, changes `internal/gatecli/farmchoice.go` and its done-when adds a `tier0` farm-first row and a `tier1` test through the farm kit.
  D4 folds `internal/gatecli/farmchoice_test.go` and D3 moves the farm helpers, so whichever run lands second meets conflicts there,
  and its row or test may need folding into the other's shape.
  For the parent: order the two, or let the later landing resolve the conflicts.

## Acceptance criteria

- D1: neither package has more test lines or top-level tests than at the merge base, `internal/gatecli` has fewer of both, and every gate passes.
- Review: D1 — `internal/reportengine`'s production files are unchanged in the diff.
- D2: each non-farm rule moved into `internal/gatecore/` is an exported pure function called by the `gatecli` function that held it, and each farm rule moved is an unexported pure function in `internal/gatecli/`;
  each sits in a `tier0` table whose rows hold the cases the deleted `tier1` steps asserted, and the flows of D4 pass over it.
- Review: D2 — the diff of each extracted rule only extracts the decision and calls it; `internal/gatecore/` gains no import outside the standard library and no farm decision; no file under `lymnet/` changes;
  any new top-level `gatecore` test carries a stated baseline raise and is named in the change description.
- Review: D3 — each package's helpers sit in its rig files, no other test file declares a hub seeder, config writer or step runner,
  no `tier0` test calls a rig helper that starts git, a hub or `lym`, and no new kind of stand-in appears in the diff.
- D4: the flows and tables listed in D4 exist at their tiers and pass; each kept or merged test's `//lym:only` marker names the same keys its steps had before.
- Review: D5 — for each deleted test, the change description's per-package list names the row or test now holding its rule,
  or names it as a wording pin, a lower package's own answer, or a past finding with no kept break that guards nothing critical.
- D5: `internal/reportengine/seam_enforcement_test.go` and `TestFarmPair` remain and pass, and `TestFarmPair` still fails when an SSH destination of a user other than the farm user is accepted.
- Review: D6 — the plan's deletion cards are one per package and cite the redundancy run D6 names; `docs/benchmarks/test-redundancy.md` is unchanged in the diff.
- Review: D7 — the change description holds, per package, test lines, top-level tests other than `TestMain`, `tier1` git calls and `tier1` processes before and after, measured as D7 says,
  with each measuring call's `tier_runs` entry as evidence, and `internal/gatecli`'s `tier1` processes after are not above its before figure.
- Review: D8 — no comment, `doc.go` or `pattern/*.md` background names a test, helper or fixture the diff removes.

## Notes for the plan writer

- Split `internal/gatecli` over cards by concern (scope and tiers, detached front, red-first, budget and green, farm), with the rig card first.
- Hand each package's cards, and each `gatecli` concern group, to its own subagent in the plan's batches, as the entry asks.
- D7's before costs need the `tier1` gate call before the first card that changes `internal/gatecli`.
