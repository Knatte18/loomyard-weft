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

The families the exploration found:

- Farm fallback outcome: the farm decisions that are pure already have `tier0` tables,
  `TestFarmRerunCause`, `TestFailOnCarriedToolSkips` and `TestFarmBar` in `internal/gatecli/farmroute_test.go`;
  a missing case of one of them becomes a row there, and no new pure fallback function is extracted.
  `TestFallbacksOverAScriptedFarm` stays a `tier1` table over the scripted farm, because its rows assert effect order:
  the lease released before each local attempt, one local slot held during it, and the records and placements written after each re-run.
  It drops a row only when a `tier0` row holds that row's decision and another kept row reaches the same local-attempt path.
  The paths are the crash or shortage re-run through `rerunAfterFarm`;
  the budget re-run through `rerunOnFarm` and `rerunOnLocalSlots`, with its ends of a farm refusal, no verdict on the farm, no local slots, a local start refused and a failed local build;
  the moved tool-skip through `runSkippedHere`; and the kept-off re-run through `rerunOnPeer`.
- Peer stay-here reasons: the `stayWithNoFarm` subtests of `TestPeerLinkDecidesWhichRunsReachAFarm` that assert `farmcore`'s peer choice
  (not approved, no approval, an SSH destination matching none or two peers) go under D5 only where a row of `TestChoosePeer` in `lymnet/farmcore/peers_test.go` holds their case;
  a `stayWithNoFarm` subtest goes only once `TestFarmBar` in `internal/gatecli/farmroute_test.go` holds a `tier0` row for its peer bar that asserts each value Go fills into the stay cause that the subtest asserts.
  For the not-approved case this is a new row whose peer is `farmcore.PeerChoice{Bar: farmcore.PeerUnlisted, Unapproved: []string{"<two names>"}}`
  and whose want, as a `holds:` prefix, names both unapproved peers and `gate.farm.peers`;
  the row uses `TestFarmBar`'s existing peer field and `holds:` matching, and the card shows it fails once `peerCause` drops `choice.Unapproved` from the cause.
  For the SSH-destination cases the existing `PeerSSHUnmatched` row's `holds:` want widens to run on through `, and gate.farm.peers is unset`, so it asserts the key name both subtests assert beside the count.
  The no-approval subtest asserts only static text, a wording pin under D5, so it goes with no new row.
  On a hub whose farm switch is on, any peer bar other than `PeerChosen` reaches `peerCause` through `farmcore.RunBar`'s `BarNoPeer`.
  The case of the farm switch turned off stays a step of the peer flow.
  `choosePeerFarm` reads the machine's peer record, so it is no `tier0` row's subject.
- Scope forms: each step of `TestGateTest_ScopeFlows` that proves a `gatecore` scope, marked-scope, carry or refusal decision is covered by, or becomes, a row of that `gatecore` function's test.
- Red-first judging: the judging cases of `TestGateRedFirst` become rows of the `TestJudgeRedFirst` tables in `internal/gatecli/redfirst_test.go`.
- Package budget: the finding and notice corners of `TestGateTest_PackageBudget` and of the budget integration tests become rows of `TestBudgetJudgment`.

Bound: an extraction changes no behaviour;
`internal/gatecore/` stays as `PATTERN-leaf-packages` defines it, standard library only and no farm decision;
no file under `lymnet/` changes, so a peer-choice or route case `farmcore`'s tables lack is filed as a board note in the `test-cut` project, never copied into `gatecli` or `gatecore`.
A `gatecli` step or subtest whose `farmcore` case no `farmcore` row holds stays as it is, and the note asks for that row;
the step goes only once the row has landed.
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
- Farm, Linux only: the listener life cycle, one live farm's lease flow and the worktree flow stay, and only rows that already run inside these `//lym:only finalize` flows stay there.
  `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` carries no marker, so it stays an unmarked test or joins an unmarked flow.
  The live lease flow keeps the `noFarm` and listener rows of `fallbackCases()` that it runs today, so a change to the scripted rows leaves its table whole.
  `TestPeerLinkDecidesWhichRunsReachAFarm` and `TestAnOwnUserRunnerTakesRunsOverThePeerLink` both carry `//lym:only finalize`,
  so they merge into one top-level test of two subtests, each building its own `newFarmRig` as today:
  the peer-link steps rewrite the sender's record and the server's policy in place, and the own-user steps write that record themselves, so one rig instance is not shared.
  The own-user prerequisites, `farmkit.SkipInsideFarmRun` and `requireSubordinateIDs` in `internal/gatecli/farmlink_integration_linux_test.go`,
  gate only the own-user subtest, never the peer-link steps.
  `TestFarmPair` and `TestFarmListenAuthenticatesTheFarm` stay; the Python and .NET farm fixture runs stay;
  `TestFallbacksOverAScriptedFarm` keeps the rows D2 keeps, at least one on each local-attempt path and each end of the budget re-run.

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
A step moves only into a test whose skip prerequisites are the step's own or narrower.
A flow asserts outcomes the package exports or records, never an unexported field.
Rationale: the fabric method; one flow per shape of use proves the wiring the rows of D2 leave out.

### D5 — What the cut deletes and keeps

Deleted:

- A narrow test whose rule a row of D2 or a test of D4 covers:
  the kept test asserts the same outcome over a case that reaches the same branch; otherwise the case becomes a row of the kept test.
  `internal/gatecli/strandrig_test.go`'s test of the production `newStrandRig` is judged this way like any other.
- An assertion that re-checks a lower package's own answer, such as a `gatecore` or `lymnet/farmcore` rule,
  `gateslot`'s config, `impactset`'s tiers or the language table's kinds; the `gatecli` decision over that answer stays tested.
  A re-check of a `lymnet/farmcore` case goes only once a `farmcore` row holds that case (D2's bound).
- A test that pins static wording of a notice, refusal or markdown heading, such as `TestNoSeamWayForward_NamesTheRecordTheParentAddsUnderTheGatesTitle`,
  `TestGateLoadRefusal_NamesTheStepAndTheWayForward` and the fixed strings `TestRenderTimingMarkdown` and `TestRenderMarkdown` assert;
  an assertion on a value Go fills into the text, such as a verb, a key name, a user, a duration or a count, moves to a row or flow.
- A test that exists for one past finding, unless its case broke before or guards something critical and no kept test catches its break, in which case it becomes a row.
- Every helper, wrapper and fixture nothing reads after the cut.

Kept:

- `internal/reportengine/seam_enforcement_test.go`.
- `TestFarmPair`'s refusal of an SSH destination whose user is not the farm user, the rule `PATTERN-gate-farm` names `gatecli`'s tests as holding,
  asserted on the refusal and on the users Go fills into it.
  The test gains one assertion beside its root case: `gate farm pair` with a destination whose user is neither root nor the farm user,
  such as `ssh://alice@127.0.0.1:1`, is refused, the refusal names the users Go fills into it, and no token file is left.
  It is an assertion in the existing test, not a new test.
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
A test D5 deletes that the report lists outside the removable set, in the "no coverage" list, or not as a candidate at all is judged by hand against D5,
including whether it makes git run module code.
The test-count gate counts a package's top-level test functions plus its subtest calls, a table's loop once (`internal/testreach`).
A card whose folds, merges or step moves would raise that count in `internal/gatecli` or `internal/reportengine` past the merge base
deletes in the same card enough of the tests they cover to keep it at or below.
The merge of `TestPeerLinkDecidesWhichRunsReachAFarm` and `TestAnOwnUserRunnerTakesRunsOverThePeerLink` adds one,
so its card deletes at least one test or subtest it covers, such as a `stayWithNoFarm` subtest that D2 lets go,
and adds in the same card the `TestFarmBar` row or widened want D2 asks for before that subtest goes, unless an earlier card added it.
The per-package deletion card takes the narrow tests no fold card removed.
Rationale: the entry's deletion paragraphs (operator, 2026-12-19).

### D7 — The change description states each package's figures before and after

For each package the change description gives, before and after:
the test lines (`wc -l` over the package's `*_test.go`), the count of top-level test functions other than `TestMain`,
and the `tier1` git calls and processes from the `latest` entry of the package's `tier: 1` row of `lym gate report --slug test-cut-gate-report`'s `package_costs`.
The before lines and top-level counts are read at the merge base the landing has, with `git show` of each `*_test.go` at that commit and no build.
The before costs are read right after a passing `lym gate test --tier 1 --no-carry --host local ./internal/gatecli` call before the run's first change to the package;
the after figures are read right after the same call run once the last card is done.
The before and after calls run on the same host, and the change description states each call's skipped-test count from its `calls` entry in `lym gate report --slug test-cut-gate-report`.
When the run merges a parent commit that adds or removes tests in either package, the change description names those tests beside the figures.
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

### Added after Discussion (parent, 2026-12-19): Order against farm-keep-runs-on-septim

Decision: No depends_on. Whichever run lands second resolves the conflicts in internal/gatecli/farmchoice.go and farmchoice_test.go. When farm-keep-runs-on-septim lands first, this run's plan and cards work on top of it: its tier0 farm-first row becomes a row of D4's placement table, and its tier1 farm-kit test is judged like any other gatecli test under D4 and D5, keeping its //lym:only keys and skip prerequisites. This settles the Open risks line and Q5.

Rationale: The other run is in Code-Burler-Fix and will almost surely land first; a depends_on would hold this run in Discussion for nothing.

### Added after Discussion (parent, 2026-12-19): F5: one Compute table test

Decision: Take (b): card 13 folds the TestCompute_* tests of Compute into one table whose rows each name their world and check.

Rationale: D4 asks for one Compute test per report; a table keeps every world as a row while cutting the test count, which is this task's aim.

### Added after Discussion (parent, 2026-12-19): F6: keep the gateLoadRefusal way-forward test

Decision: Take (a): card 11 keeps TestGateLoadRefusal_NamesTheStepAndTheWayForward, and 00-overview.md records as a Shared Decision that which way forward gateLoadRefusal picks per step is a rule, not wording.

Rationale: The branch choice is behaviour only this test holds, and no row or flow reaching gateLoadRefusal is verified to take it; deleting it would drop the rule.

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

- D1, D2's split of rule homes (non-farm rules move to `internal/gatecore/`, farm rules stay in `internal/gatecli/`) and D4's merge of the peer-link and own-user flows were auto-picks;
  the question ledger gives each, and review round 1 settled the merge's shape from the code.

## Open risks

- `farm-keep-runs-on-septim`, in Darn-Write, changes `internal/gatecli/farmchoice.go` and its done-when adds a `tier0` farm-first row and a `tier1` test through the farm kit.
  D4 folds `internal/gatecli/farmchoice_test.go` and D3 moves the farm helpers, so whichever run lands second meets conflicts there,
  and its row or test may need folding into the other's shape.
  For the parent: order the two, or let the later landing resolve the conflicts.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - missing-farmcore-case-untested-while-note-waits (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - removed-assertions-without-measured-cause (class decision, severity MEDIUM, open in rounds 1)
  - uncommitted-edit-during-run-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: neither package has more test lines or top-level tests than at the merge base the landing has (D7), `internal/gatecli` has fewer of both, and every gate passes.
- Review: D1 — `internal/reportengine`'s production files are unchanged in the diff.
- D2: each non-farm rule moved into `internal/gatecore/` is an exported pure function called by the `gatecli` function that held it;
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
  with each measuring call's `tier_runs` entry as evidence.
  When the run merged no parent commit that adds or removes tests in either package, `internal/gatecli`'s `tier1` processes after are not above its before figure;
  otherwise the stated figures and the named merged-in tests are checked.
- Review: D8 — no comment, `doc.go` or `pattern/*.md` background names a test, helper or fixture the diff removes.

## Notes for the plan writer

- Split `internal/gatecli` over cards by concern (scope and tiers, detached front, red-first, budget and green, farm), with the rig card first.
- Hand each package's cards, and each `gatecli` concern group, to its own subagent in the plan's batches, as the entry asks.
- D7's before costs need the `tier1` gate call before the first card that changes `internal/gatecli`.

## Rulings

<!-- lym:ruling arbiter-r1-88f48f -->
- Ruled by arbiter on 2026-12-20, on finding F2, at round 1 at Code-Bouncer of run test-cut-gate-report: Keep all four removals: cards 3, 10, 11 and 14 ask for each under D2/D5 and the F6 decision, and the trailers' missing measured cause is accepted.
<!-- /lym:ruling arbiter-r1-88f48f -->
