# Decision record — test-cut-loom-plan

## Goal

Cut the tests of `internal/loomcli`, `internal/planparser`, `internal/planglyph`, `internal/loomrecipe`, `internal/loomengine` and `internal/burlerengine`
to table tests of pure rules and a few broad flows, following the fabric engine's cut (commits `836cd4121`, `762fdbfba`, `42172d7c2`, `1031baff2`, `de651725f`).
Each package keeps every rule tested, in a table row or a kept flow, and loses the narrow tests those cover,
the tests that re-check a lower package's rule, and the tests that pin wording or one past finding.

## Scope

In:

- The six packages the entry touches: their test files, test helpers and test fixtures.
- Production code of the six packages only where a rule moves into a pure function (D2), with no change of behaviour.
- The ratchet entries of `cmd/lym/filelength_test.go` for a production file a rule move shrinks (D2).
- The cap in `internal/loomcli/builderbudget_test.go` (D4).
- Text and allowlist entries that name a test, test file, helper or fixture the cut moves or removes (D8).

Out:

- `internal/loomcore`: its existing tests are already rows over facts, and D2 finds no `loomcli` rule that moves into it.
- Other packages whose tests call into the six, such as `internal/websterengine`, `internal/loomshed` and `internal/shedrecipe`;
  other `test-cut` entries own them.
- Test kits shared with other packages, such as `internal/testkit/plankit` and `internal/testkit/shedfake`: they stay as they are.
- Replacing a standing fake with the real module or a recording: the stand-in inventory's own sweep.
- Any change of what a verb, recipe, parser, validation, prompt or review round does.

## Decisions

### D1 — Six packages, each cut on its own

Each package the entry touches is cut by the method of D2 to D5, judged on its own rules.
`internal/loomcli` already had its rules moved into `internal/loomcore` and its hub flows cut by earlier commits,
so its work is chiefly the `tier0` fold of D5 and the homes D4 names for its single-case `tier1` flows.
`internal/planglyph` holds the one other git-heavy `tier1` set; the other four packages run no git and are cut by folding.
Rationale: the entry's method, and its line that a package needing no rule move gets only a fold.

### D2 — A rule reached only through I/O or a hub moves into a pure function

A decision a test today reaches only through a real hub, real git, a temp-dir tree or a fake engine,
with no table over the decision itself, moves into a pure function with one `tier0` table test:

- `internal/loomcli`: a decision a `tier1` flow asserts that `internal/loomcore` lacks moves into `internal/loomcore`, as `PATTERN-loom-core` requires,
  keeping its refusal and way-forward words.
  Each candidate the exploration named, settled against the code at base:
  - The resume refusal is decided by `loomcore.ResumeStepOf` and `loomcore.NoLiveDriverRefusal` (`internal/loomcore/driverstrand.go`),
    with rows in `driverstrand_test.go`; nothing moves, and the `loomcli` assertion of it goes.
  - The refusal kind per bootstrap state is decided by `stepKindForBootstrapStage` (`internal/loomcli/step.go`), a pure function with a `tier0` table in `step_test.go`.
    It maps onto `shedverbs`' kind vocabulary, which `PATTERN-leaf-packages` keeps out of `internal/loomcore`, so nothing moves.
    `TestLoomVerbsOverABadReedPair` keeps its `lym loom step` refusals as checks of the wiring, and the mapping's other cases stay rows of that table.
  - The Ahead-Await row choices are decided by `internal/loomshed`'s Ahead-Await and Dependency-Await rows;
    `loomcli`'s `aheadwiring.go` reads through `loomcore.StuckCount`, `LandingsOf`, `StandDependencies`, `PlannedCandidate` and `RetriesDeferredWrite`, so nothing moves.
  - The local-landing row choices are decided by `internal/landingshed`;
    `loomcli`'s landing seams decide through `loomcore` rows in `landingreads.go`, such as `ClassifyUpstreamRead`, `StepAfterRecordCommit` and `OutcomeOfRecordPush`, so nothing moves.
  - The parent-push settle rules are decided by `internal/runpusher` (`parent.go`'s `settleLandings`, `settleOnOrigin` and `decideParentPush`);
    nothing moves, and the flow's assertions of them are a lower package's own answer under D5.
  - The notice stamp: `orchcli.WithRunAutonomy` stamps the autonomy, applied through `orchcli.NotifyParentHalt` (`internal/orchcli/notify.go`), and `loomcore.ParentNoticeLine` puts the slug first;
    nothing moves, and the stamp's format is `orchcli`'s own answer, but which seam stamps is `loomcli`'s wiring.
    The driver seam (`internal/loomcli/drivewiring.go:207`) and the pre-push check (`internal/loomcli/prepush.go:207`) post through `orchcli.NotifyParentHalt`,
    and the verify-budget notice posts unstamped through `orchcli.NotifyParent`, with a line that names the worktree (`internal/loomcli/darnwiring.go:316-317`).
    So the `notifystamp` flow's per-seam assertion of which notice carries the autonomy stays, in the pair-hub family it folds into,
    and only its check of the stamp's format goes.
  - The first-seed-only stencil pin rule is decided in `loomcli`, by `seedAndCommitBootstrap`'s `seedErr == nil` guard around `writeStencilPins` (`internal/loomcli/sharedbootstrap.go`),
    the same first-seed test the run-usage write and the friction-directory clear take.
    It stays: `seedErr` is `loomshed.Seed`'s answer, which a leaf `loomcore` function cannot classify, and a function over the resulting boolean would decide nothing.
    D4 gives its flow a home.
  No `loomcli` rule moves, so D2 changes no `loomcli` production code.
- `internal/planglyph`: the classification of a `git` run and of quarry's answer becomes one pure function over facts:
  whether git rejected the run, failed or gave no answer, what quarry returned, and, for `EncloseAt`, whether the answer holds one result per target.
  `Delta` and `EncloseAt` both call it, so neither keeps an inline copy of the precedence.
  It keeps today's precedence: a captured git failure outranks quarry's answer, even a successful one, and is returned wrapped as itself, outside `ErrQuarryUnavailable`;
  a quarry error alone, and after it an answer of the wrong length, is wrapped in `ErrQuarryUnavailable`, which the callers of `Delta` branch on.
- `internal/burlerengine`: the decision `concludeReview` and `concludeFix` make (`internal/burlerengine/review.go`, `fix.go`) becomes a pure function over facts, in today's precedence:
  first the run error, which the caller classifies with `errors.Is` into the package's own booleans:
  seat not stopped, which outranks not started; not started without a setup screen; requirements unmet, which counts only under a fix fan;
  any other run error returns an empty result and an error that wraps it.
  For a review, the assist reports are copied with `keepAssistReports` once the run-error branch passes, whatever the outcome (`internal/burlerengine/review.go:291-295`).
  Then the outcome: a half not done returns the result with a nil error.
  Then, for a done fixer under a fix fan, the fork audit, which the function computes from the chair's fork audit and the lens count with `auditFixRound`
  (`internal/burlerengine/cluster.go:940-969`, which does no I/O).
  A violation outranks a failed gate.
  The caller logs the audit's warnings and sets `Forks` and `Warnings` only when the result says the audit ran (`fix.go:369-381`).
  Then the gate: a failed review gate is an error naming its reason, or its findings when it carries no reason, and a failed fix gate returns the gate with a nil error.
  The function's result names the ordered reads still due, of `keepAssistReports`, `acceptReview` and `acceptedReview`, and the caller runs them in today's order,
  so `keepAssistReports` then return, and `keepAssistReports` then `acceptReview`, are both expressible.
- `internal/loomengine`, `internal/planparser` and `internal/loomrecipe`: no move; their decisions already sit in functions a table can call.

The function takes a fact struct its own package declares and returns a value of the package's own type;
the caller keeps its reads and effects and acts on that value.
A row builds the package's own facts, never another module's output, as `PATTERN-test-stand-ins` admits for a module's own state,
and a row sits in a `tier0` file and never calls the exec its function was split from.
A moved rule goes into a new production file, and a ratchet-listed file it shrinks has its entry in `cmd/lym/filelength_test.go` lowered to its new length.
Bound: a rule whose move would change behaviour keeps its code, and its tests only fold.
Rationale: the fabric method; a table row is the cheapest home for a rule.

### D3 — One shared rig per package

- `internal/loomcli`: `internal/loomcli/hubfixture_helper_test.go` stays the hub rig.
  The local receiver and fake builders of the decision, halt, card, raddle, resume and driver-arm tests fold into one set of receivers in one support file,
  and the overlapping status, run-state and config file writers fold into one writer each.
- `internal/planglyph`: one real-git rig serves the flows of D4, built on the `testdata/glyphchain` module; the per-file repository builders fold into it.
- `internal/planparser`: `testdata/goodplan` stays the fixture, and one builder makes a plan that differs from it by one card or field.
- `internal/loomrecipe`: `internal/loomrecipe/fixture_test.go` stays the rig and takes the shape helpers the shipped-recipe tests share.
- `internal/loomengine`: one set of config, stencil and spec seeders replaces the overlapping per-file ones.
- `internal/burlerengine`: the standing `fakeShuttle` and its script helpers, the profile fixtures and the stencil seeders move into one support file,
  with one copy of each duplicated helper; the `TestMain` branch that serves the kept cross-process test's re-exec stays.

Bound: a rig folds the standing fakes and adds no new kind of stand-in;
`fakeShuttle` and `internal/testkit/shedfake` stay until the inventory's sweep.
Rationale: the exploration found several builders per package doing the same job.

### D4 — A few broad flows per package

Each package's flows drive what it exports and assert outcomes or records, never an unexported field:

- `internal/loomcli`, `tier1`: the family flows over registered hub templates stay the flows.
  Each single-case `tier1` flow has its home named here:
  - `prreview_mail` and `notifystamp` run over `pairHubRegistration` and fold into a pair-hub family flow.
  - `TestLoomVerbsOverABadReedPair` (`smoke_prebootstrap`) runs over `badReedUpRegistration`, which no family uses, and stays as its own flow;
    it takes the `stencilpins` step and the origin-record heal step below.
  - `brokerrun` and `resumerefusal` run over `providerlessHubRegistration`, which no `tier1` family uses, and each stays as its own flow:
    the broker-run rows need a pair with no seeded run and set `PATH` and `XDG_STATE_HOME`, so they never run in parallel,
    while the resume step needs a seeded go-driver run.
    The resume step keeps its build-stamp and reed-state assertions, and its assertion of the refusal's words goes under D2.
  - `lintfamily` runs over plain repositories, shares no hub shape and stays as its own flow.
  - `stencilpins` shares no hub shape and calls the unexported `seedAndCommitBootstrap` over a bare temp dir, and its rule stays in `loomcli` (D2).
    Its case becomes a step of `TestLoomVerbsOverABadReedPair`, right after the origin-record heal step below and before the step that seeds a wrong parent:
    the step reseeds a tapestry run, gives the hub's stencils directory the reconciled copies with `seedStencilCopies`,
    drops the run's status file and enters through `lym loom step`, whose bootstrap seeds and writes the pins before reed Up refuses
    (`internal/loomcli/arm.go:720,733`; `sharedbootstrap.go:149-176`);
    it then edits an installed stencil, enters again through `lym loom step`, and asserts with `shedrun.ReadStencilPins` that the pins equal the first seed's.
    `internal/loomcli/stencilpins_integration_test.go` goes;
    `stencilpins.go` and `stencilpins_test.go`, which holds `editInstalledStencil` and `TestResumeVerb_NamesStencilsChangedSinceTheRunStarted`, stay.
  - `resumerefusal`'s second case, the bootstrap committing an origin record a crash left untracked (`resumerefusal_integration_test.go:66-99`), guards run state:
    an untracked record would permanently fail `fabricengine.Clean`'s first precondition row.
    It enters today through the unexported `c.wire` and `c.seedAndCommitBootstrap`,
    and becomes a step of `TestLoomVerbsOverABadReedPair` right after the step that refuses with the bootstrap kind at reed Up, whose bootstrap passes in that state.
    The step removes the tracked origin record and commits,
    writes it uncommitted with `fabricengine.WriteOrigin` and the parent the removed record named, enters through `lym loom step`,
    whose bootstrap commits the record before reed Up refuses, and asserts the origin path clean.
  The two steps add their bootstraps' git calls to `TestLoomVerbsOverABadReedPair`, which D4's bound and its git-call criterion count against the folds' savings.
  `builderCallCap` in `internal/loomcli/builderbudget_test.go` is lowered to the count of builder call sites the cut leaves,
  counted after the run's last merge of its parent branch, so a site a parent landing added is counted in.
- `internal/loomcli`, `tier2`: the four flows stay as they are.
- `internal/planglyph`, `tier1`: the eight tests become two.
  One real-git flow over one repository of a few commits drives `Delta`, `EncloseAt`, handle binding, the on-disk rewrite and the done checks,
  with the rename-drift case fed quarry's real rename answer;
  it keeps each leg the five glyphchain tests drive today: delta, unreferenced handle, rework generations, redundant package and typed caller coverage.
  One hostile-git test holds the planted fsmonitor and clean-filter case and one exec per stand-in `git` shape.
- `internal/planparser`, `tier0`: the golden-fixture parse and the zero-findings validation are the flow;
  the `Validate` findings share one table over a plan the rig varies from the golden one, holding a row for a finding that broke before or guards a record;
  renumber, rewrite and amendment cases become one table with their refusals.
- `internal/loomrecipe`, `tier0`: one table over the recipe variants (darn, hardener, pawl, raddle, sampler, block) for row order, rings and profile;
  one table of the shipped-recipe consistency rules;
  and three flows through the real shed over the rig: a sequence flow, a resume flow, and an escalation and review-budget flow.
  These flows assert the routes the recipe's own rows and settings produce,
  such as a spent Bouncer budget blocking, a stuck run going on at its declared target, and a crash resume recalling its row.
- `internal/loomengine`, `tier0`: one table each for config load, refusal and warning; model and timeout resolution; seat tables over config rows;
  and arbiter records, with one record round-trip flow.
- `internal/burlerengine`, `tier0`: one engine flow of `Review`, `Fix` and `Resume` over the rig,
  which also drives a run error through the caller's `errors.Is` classification,
  the single-fixer `ErrRequirementsUnmet` case today's row pins (`internal/burlerengine/fix_test.go:315`) included,
  so the mapping from error to the function's booleans (`review.go:278-287`, `fix.go:357-367`) stays reached by a kept test;
  one table of parent-ask and assist record moves;
  one prompt table whose rows assert the values Go fills and the fragments Go chooses, with no row per marker.
  The `tier1` cross-process kept-copies test and the four `tier3` smoke tests stay.

Bound: a flow sits at the lowest tier its real modules run in, and no flow raises a package's cost baseline.
Rationale: the fabric method; one flow per shape of use proves the wiring that the rows leave out.

### D5 — What the cut deletes and keeps

Deleted:

- A narrow test whose rule a row of D2 or D4, an existing table, or a flow of D4 covers.
- A `loomcli` test of a rule a `loomcore` row decides, as `PATTERN-loom-core` already requires.
- An assertion that re-checks a lower package's own answer, where the package under test adds no rule of its own over it:
  `shedengine`'s generic routing mechanics in the `loomrecipe` tests, which do not depend on the recipe's rows or settings;
  `configengine`'s layering and tag rules in `loomengine`;
  `planparser`'s path values in `loomengine`'s seat tables;
  `runpusher`'s parent-push settle rules and the format of `orchcli`'s autonomy stamp in `loomcli`'s flows;
  the shuttle's own classification of a session, such as finished or dead, in `burlerengine`,
  whose own branches over the run error stay tested, the classification in D4's engine flow and the decision over its booleans in rows of D2's function;
  and quarry's or `plankit`'s registries in `planparser`.
  The package's decision over that answer stays tested, as a row over its own facts (D2) or in a flow of D4.
- A test that pins the static wording of a stencil, prompt, help text, notice or message;
  an assertion on a value Go fills or a fragment Go chooses moves to a row or flow.
  A refusal's way forward that Go names stays asserted where its rule is tested.
- A test that exists for one past finding, unless its case broke before and no kept test catches its break, in which case it becomes a row.
- Every helper, wrapper, export-for-test and fixture file nothing reads after the cut, a `testdata/glyphchain` subdirectory included once no kept test of the package reads it.

Kept:

- The repository and seam guards: `internal/loomcli/builderbudget_test.go`, `internal/loomcli/fixtureprocesses_integration_linux_test.go`,
  `internal/loomrecipe/seam_enforcement_test.go`, `internal/loomrecipe/overlay_seam_guard_test.go`,
  `internal/planglyph/chokepoint_enforcement_test.go`, `internal/planglyph/status_enforcement_test.go` and `internal/planparser/shape_enforcement_test.go`.
  Their seeded self-tests may fold into one table per guard.
- `TestValidate_GoldenFixture_ZeroFindings`, which `pattern/PATTERN-sole-parsers.md` names.
- `TestParentAsks_KeptCopiesAcrossProcesses` and the `tier3` tests.
- Every exported function of the six packages that another package's tests or a shared kit call, such as through `plankit` or `shedfake`.

A test carrying `//testtiming:keep` is judged like any other; its marker goes with it.
`docs/benchmarks/test-redundancy.md` is evidence, never a verdict: its sections for these packages predate the current tests.
Rationale: the entry's method, and the test-economy rule that a case gets its own test only when it broke before or guards something critical.

### D6 — The change description states each package's figures before and after

For each of the six packages the change description gives, before and after:
the test lines (`wc -l` over the package's `*_test.go`), the count of top-level test functions other than `TestMain`,
and the `tier1` git calls and processes of the run's own `lym gate test --tier 1 --no-carry` call over the six packages.
`--no-carry` runs the tier even where its last green run covers the unchanged tree, so the call starts the test binaries.
A cost figure is the one that call measured: the `package_costs` entry of `lym gate report` whose `latest.measured` time and `latest.host` match the call,
read with `lym gate report --slug test-cut-loom-plan` right after the call:
`--slug` drops other slugs' records before `latest` is computed (`internal/gatecli/report.go:177-178`, `269-270`, `328-333`),
so the entry is this run's newest cost of the package and tier, and the match on `latest.measured`, the tier run's start, and `latest.host` picks the call's own.
For a package that holds `tier1` tests, the figure counts only when its `latest.processes` is non-zero, the evidence that the call reached the tests.
The tool facts this rests on: `lym gate report --help` states that `package_costs` gives each package's baseline and newest cost, and that `--slug` keeps one slug's records (`internal/gatecli/report.go:177-178`, `269-270`, `328-333`);
the `latest` entry carries `host` and `measured`, as `lym gate report --envelope` shows;
a tier command runs with `-count=1` unless `gate.tiers.<tier>.test_cache` is set (`internal/gatecli/doc.go`, its test result cache section),
and a cached package stays unmeasured (`internal/gatecli/counters.go`, `observeBudget`).
The lines and counts before are those at the merge base.
The costs before come from such a call the run makes before its first change to the six packages, the costs after from its last such call.
A package that holds no `tier1` test starts no binary in a `tier1` call and is stated as having no `tier1` test, before and after.
The description names any landing merged from the parent in between, since `git-reads-in-process` also moves the git calls of `loomcli`'s flows.
Rationale: the entry's done-when; `PATTERN-test-speed` states a cheaper-test aim in its counts, never in seconds.

### D8 — Text that names a moved or removed test follows the cut

A comment, `doc.go` paragraph, `//testtiming:keep` reason, `pattern/*.md` background or row of a `docs/research/no-fake-other-modules/` inventory file,
in any package, that names a test, test file, helper, fake type or fixture the cut moves or removes is updated to name what replaced it, or drops the name.
So is a guard's allowlist entry keyed on a test file the cut moves or removes, such as the one `cmd/lym/tiersleep_test.go` keys on `internal/loomcli/validateprogress_test.go`:
it follows the file, or goes with it.
A background's edit changes no PATTERN entry line, and an inventory's verdicts and preamble stay.
A dated research report or benchmark that names a test is a measurement of its day and stays as it is.
Rationale: a name left pointing at a deleted test misleads the next reader, and a stale allowlist entry fails its guard.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (arbiter, 2026-12-19): The redundancy report runs over tier0 and tier1, is evidence checked by hand, and the plan's other cards are named

Decision: This entry amends the added entry 'Deletion goes by the redundancy report, one card per package' in three clauses and keeps the rest of it: one deletion card per package, working from the report's list, never one card per test. (1) The command is 'go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>' in place of '-tags integration,tmux', which names no tier and so measures tier0 alone (cmd/testtiming/main.go tierSelection; redundancy.go redundancyTags), leaving every tier1 test and kept tier1 flow unmeasured. tier2 is left out: D4 keeps loomcli's four tier2 flows as they are, and the report lists a test in a tier2 file under 'no coverage' anyway. (2) The clause 'the report run after the cut is the proof that no deleted test was the only holder of a rule' is replaced by: the report's list is evidence, never a verdict, as D5 and PATTERN-test-speed's Test economy section say. The coder deletes a listed candidate only after checking by hand that a kept row or flow asserts what it asserts, deletes together only tests of the report's removable set, and keeps or folds a candidate whose assertions differ. The proof that no rule is left untested is D5's review criterion: the change description's per-package list names, for each deleted test, the row or flow now holding its rule, or names it as a wording pin, a lower package's own answer or a past finding with no kept break. (3) The clause 'The planner writes cards only for the new broad flows and the core rows' is replaced by: each package's batch opens with its rig card (D3), as the Notes for the plan writer ask; then cards for D2's moved rules and D4's flows and folds, loomcli's split by family as the Notes ask; then the package's one deletion card last. A card that moves or removes a test, test file, helper or fixture carries D8's text and allowlist updates for what it moves or removes. loomcli's deletion card lowers builderCallCap (D4), counted as D4 says.

Rationale: Answers review finding F11 (parent-entry-redundancy-report-tags-proof-and-cards) from the record itself: the tag fact is the code's, the evidence rule is D5's and PATTERN-test-speed's, and the card order is the Notes'. It keeps the core of the added entry, which is report-driven deletion with one card per package. D5's evidence line stays true as written. The support log's rejected alternative concerns the stale lists of docs/benchmarks/test-redundancy.md used without a hand check, which this entry does not do.

### Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file

Decision: Every redundancy run of this task is go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-<task slug>.md, with tier2 added to the tags when a measured package holds tier2 tests. It replaces the integration,tmux spelling in this record's earlier entries. The file is not committed; the plan names the stderr line 'redundancy: <pkg> (<n> tests)' and the report's candidate list as the evidence.

Rationale: With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.

### Added after Discussion (parent, 2026-12-20): Test-cut ledger: figures and removed tests

Decision: Per package, test lines / top-level tests / tier1 git calls / tier1 processes, before -> after: loomcli 39891/322/5058/5065 -> 36405/249/5020/5027; planparser 9456/124 -> 7157/70 (no tier1 test); planglyph 8999/107/1211/1211 -> 8797/94/915/915; loomrecipe 6839/82 -> 5444/42 (no tier1 test); loomengine 6064/51 -> 4660/25 (no tier1 test); burlerengine 8136/66/0/1 -> 7092/26/0/1. Before at merge base ffbdc9460 on septim, 2026-12-19T17:07:16+01:00; after on septim, 2026-12-20T09:27:02+01:00; no landing merged from the parent in between; builderCallCap stays 222. The per-package removed-test lists are the 'Removed tests: <package>' sections of /home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan/.scratch/test-cut-loom-plan-ledger.md: the Describe session reads that file by this path and carries the lists into the change description.

Rationale: Card 33 asks for the ledger in the record, since the Describe session reads the record; the lists pass the size one decision notice may carry, so the record names their file.

## Constraints

- Discussion-time snapshot at base `ffbdc9460`, 2026-12-19, for scale; D6's measurements are the figures the change states:

  | Package | Test lines | Top-level tests, `TestMain` included | `tier1` git calls | `tier1` processes |
  |---|---|---|---|---|
  | `loomcli` | 39891 | 323 | 5444 | 5451 |
  | `planparser` | 9456 | 125 | no `tier1` test | no `tier1` test |
  | `planglyph` | 8999 | 108 | 1211 | 1211 |
  | `loomrecipe` | 6839 | 83 | no `tier1` test | no `tier1` test |
  | `loomengine` | 6064 | 52 | no `tier1` test | no `tier1` test |
  | `burlerengine` | 8136 | 67 | 0 | 1 |

  Lines and tests from `wc -l` and `grep '^func Test'` over each package's `*_test.go`;
  costs from the newest `tier1` row of `lym gate report`'s `package_costs`, whose run is of unknown source.
- `PATTERN-loom-core`: a `loomcli` rule lives in `internal/loomcore` over read facts, with its words kept; `loomcli`'s `tier1` and `tier2` tests enter only through the surfaces it lists.
- `PATTERN-test-speed`: every test the cut adds or reshapes opens with its `tiergate.Require`, one test file names one tier,
  a `tier0` file starts no process, and a test that touches no process-global state calls `t.Parallel`.
- `PATTERN-test-stand-ins`: no new stand-in for a repository module; a row builds the package's own facts.
- `PATTERN-test-only-code`: a pure function moved by D2 is called by production; an export-for-test nothing calls after the cut goes (D5).
- `PATTERN-file-length`: a new production file stays within 1000 lines; a ratchet-listed file does not grow, and its entry follows it down (D2).
- `PATTERN-leaf-packages`: `internal/loomcore` imports only the standard library and does no I/O, which keeps a rule over another package's vocabulary out of it (D2).

## Auto-mode assumptions

- No operator answered; each decision is the writer's pick from the exploration and the fabric method.

## Open risks

- `git-reads-in-process`, at Code-Burler-Fix, edits none of the six packages, but a mid-run landing of it moves `loomcli`'s `tier1` git calls; D6 has the description name it.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - F10 (class design, severity BLOCKING, open in rounds 2)
  - F11 (class decision, severity BLOCKING, open in rounds 2; answered since by: The redundancy report runs over tier0 and tier1, is evidence checked by hand, and the plan's other cards are named)
  - d2-burler-function-omits-branches-and-order (class design, severity MEDIUM, open in rounds 1, 2)
  - d2-loomcli-candidate-verdicts-deferred-to-plan (class design, severity MEDIUM, open in rounds 2)
  - d6-cost-call-may-be-carried-unproven (class design, severity MEDIUM, open in rounds 1, 2)
  - parent-entry-redundancy-report-tags-proof-and-cards (class decision, severity BLOCKING, open in rounds 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - status-commit-empty-record-dir-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: none of the six packages has more test lines or top-level tests than at the merge base, each of the six has fewer test lines, and every gate passes.
- D2: each rule moved into a pure function has one `tier0` table test whose rows hold each case that broke before or guards a record or run state,
  each row building its package's own facts;
  its caller calls the function, and the flows of D4 pass over it.
  The `loomcli` assertions of the candidates D2 finds decided by a `loomcore` row are gone.
- D2: `planglyph`'s classification table holds a row where git failed and quarry answered,
  which yields an error that wraps the captured git failure, matchable with `errors.Is` and `errors.As`, and that `errors.Is` does not match to `ErrQuarryUnavailable`,
  and a row where quarry alone failed, which yields an error `errors.Is` matches to `ErrQuarryUnavailable`; `Delta` and `EncloseAt` both call the function.
- D2: `burlerengine`'s table holds a row for each branch of its precedence that broke before or guards a run's state.
- Review: D2 — no change of behaviour; the diff of each moved rule's production code only extracts the decision and calls it,
  the rule sits in a new file, and each shrunk ratchet-listed file's entry in `cmd/lym/filelength_test.go` is lowered to its new length.
- Review: D3 — each package's rig is one file set, no two test files declare helpers doing the same job, and no new kind of stand-in appears in the diff.
- D4: `internal/planglyph` holds two `tier1` tests, and the legs D4 lists each have an assertion in its real-git flow.
- D4: `loomcli`'s `builderCallCap` equals the builder call sites the cut leaves after its last parent merge, so the cap test fails on one more;
  `loomcli`'s and `planglyph`'s `tier1` git calls from D6's figure after are not above their figures before.
- D4: the flows D4 lists exist at their tiers and drive only exported calls, `lym loom` verbs or the surfaces `PATTERN-loom-core` lists;
  each `loomrecipe` flow asserts a route the recipe's own rows or settings decide.
- Review: D5 — for each deleted test, the change description's per-package list names the row or flow now holding its rule,
  or names it as a wording pin, a lower package's own answer, or a past finding with no kept break.
- D5: the tests D5 keeps remain and pass under their names, and every package that calls an export of the six still builds and passes.
- Review: D6 — the change description holds, per package, test lines, top-level tests other than `TestMain`, `tier1` git calls and `tier1` processes before and after,
  each cost from a `lym gate test --tier 1 --no-carry` call and the entry, read with `--slug test-cut-loom-plan`, whose `latest.measured` time and `latest.host` match it,
  with a non-zero `latest.processes` for each package that holds `tier1` tests, a package with no `tier1` test stated as such,
  and any parent landing merged in between named.
- D8: `cmd/lym/tiersleep_test.go` and every other guard with an allowlist entry keyed on a test file of the six pass.
- Review: D8 — no comment, `doc.go`, `//testtiming:keep` reason, `pattern/*.md` background or `docs/research/no-fake-other-modules/` row names a test, test file, helper, fake type or fixture the diff moves or removes.

## Notes for the plan writer

- The change is wide: each package is its own batch, handed to its own subagent, as the entry asks.
- `loomcli` holds about half the test lines; split it over several cards by family (decision verbs, driver start and bootstrap, wiring, verbs and predicates, `tier1` folds), with its rig card first.
- In each package the rig card precedes its flow and fold cards.
- D6's costs before need a `lym gate test --tier 1 --no-carry` call over the six packages before the first card that changes them.
