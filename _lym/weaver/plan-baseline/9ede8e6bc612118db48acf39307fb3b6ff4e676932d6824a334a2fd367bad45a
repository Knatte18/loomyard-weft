---
format: 5
approved: true
language: go
---

# Plan: cut the tests of the loom packages

Cut the tests of `internal/loomcli`, `internal/planglyph`, `internal/planparser`, `internal/loomrecipe`, `internal/loomengine` and `internal/burlerengine` to table tests of pure rules and a few broad flows, as the fabric engine's cut did.
Each package is its own batch: its rig card first, then its moved rules, flows and folds, then its one deletion card driven by the redundancy report.
Two rules move into pure functions, `planglyph`'s git-query classification and `burlerengine`'s half conclusion; no `loomcli` rule moves, and `internal/loomcore` is out of scope.

## Card Index

1 — loomcli-rig — measure the six packages before the cut, then fold loomcli's receivers, fakes and writers into one support set
2 — loomcli-decision-verbs-fold — fold loomcli's decision and card verb tier0 tests into tables
3 — loomcli-driver-bootstrap-fold — fold loomcli's driver start and bootstrap tier0 tests into tables
4 — loomcli-wiring-fold — fold loomcli's tier0 wiring tests into tables
5 — loomcli-verbs-predicates-fold — fold loomcli's remaining tier0 verb and predicate tests into tables
6 — loomcli-pairhub-family-fold — make the prreview_mail and notifystamp flows steps of the pair-hub wiring flow
7 — loomcli-badreed-steps — move the stencil-pin and origin-heal cases into the bad-reed pair flow and cut the resume flow
8 — loomcli-parentpush-lower-answers — drop runpusher's settle rules from loomcli's parent-push flow
9 — loomcli-deletion — delete loomcli's report-listed redundant tests and lower builderCallCap
10 — planglyph-rig — fold planglyph's fixture copiers into one under the real-git rig
11 — planglyph-git-classification — move the git-query classification of Delta and EncloseAt into one pure function
12 — planglyph-two-flows — cut planglyph's eight tier1 tests to one real-git flow and one hostile-git test
13 — planglyph-deletion — delete planglyph's report-listed redundant tests
14 — planparser-rig — add one golden-plan variant builder and fold the overview writers
15 — planparser-findings-table — fold the Validate finding tests into one table over golden-plan variants
16 — planparser-rewrites-table — fold the renumber, rewrite, approve and amendment tests into one table
17 — planparser-deletion — delete planparser's report-listed redundant tests and its quarry-registry check
18 — loomrecipe-rig — move the shared shape helpers into the fixture rig
19 — loomrecipe-variants-table — fold the per-recipe shape tests into one variants table
20 — loomrecipe-rules-table — fold the shipped-recipe consistency tests into one rules table
21 — loomrecipe-shed-flows — cut the real-shed tests to a sequence, a resume and an escalation flow
22 — loomrecipe-deletion — delete loomrecipe's report-listed redundant tests
23 — loomengine-rig — fold loomengine's config, stencil, spec and layout seeders
24 — loomengine-config-tables — one table each for config load, refusal, warning, and model and timeout resolution
25 — loomengine-seat-arbiter-tables — one table of seat tables and one of arbiter records
26 — loomengine-deletion — delete loomengine's report-listed redundant tests
27 — burlerengine-rig — move burlerengine's fakes and fixtures into one support file
28 — burlerengine-conclusion-rule — move the review and fix conclusion into one pure function
29 — burlerengine-engine-flow — cut the engine tests to one Review, Fix and Resume flow
30 — burlerengine-prompt-table — fold the prompt tests into one table of filled values and chosen fragments
31 — burlerengine-records-table — fold the parent-ask and assist record tests into one table
32 — burlerengine-deletion — delete burlerengine's report-listed redundant tests
33 — measure-after — measure the six packages after the cut, recount builderCallCap and hand the ledger to the parent

## Shared Decisions

### Decision: deletion-by-report

- **Decision:** Each package's last card deletes its narrow tests from the candidate list of one redundancy run,
  `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-loom-plan.md`,
  with `tier2` added for `internal/loomcli`, the one package holding `tier2` tests; `burlerengine`'s `tier3` stays out.
  The card first removes a report an earlier run left, `rm -f .scratch/test-redundancy-test-cut-loom-plan.md`, since a run whose tags differ from the file's header refuses and the loomcli run's header holds `tier2`.
  The file is never committed; the stderr line `redundancy: <pkg> (<n> tests)` and the candidate list are the evidence, and a candidate goes only after a hand check that a kept row or flow asserts what it asserts.
  A run that exits 1, or lists a package as failing to build or list, is no evidence: the card fixes the build or the failing test and runs the command again.
  A test the report lists as failed is never a deletion candidate.
  The planner writes no card per test.
- **Rationale:** the decision record's entries added after Discussion.
- **Applies to:** cards 9, 13, 17, 22, 26, 32

### Decision: package-wide targets for rig, fold and deletion cards

- **Decision:** A card whose edits spread over many test helpers or tests of one package, chosen at code time by a rule the card states, targets the package's unit glyph, such as `internal/loomcli#`.
  Its Intent names the files it changes and bounds it to test files; no such card changes production code.
  A card whose targets are known, a moved rule, a flow or a fold of named tests, lists its member glyphs.
- **Rationale:** the redundancy report and the per-file helper folds decide their members at code time, and the unit glyph covers every caller they touch.
- **Applies to:** cards 1–5, 9, 13, 17, 22, 23, 26, 27, 32

### Decision: the test-cut ledger

- **Decision:** `.scratch/test-cut-loom-plan-ledger.md`, a transient draft card 1 creates, carries D6's figures before and after, measured by cards 1 and 33,
  and one line per removed test: the row or flow now holding its rule, or its reason (a wording pin, a lower package's own answer, a past finding with no kept break).
  The landing's Describe session reads the decision record, never `.scratch`, so card 33 posts the ledger to the parent and asks it to record the figures and per-package lists with `lym loom decision add`;
  the description takes them from that entry (D5's and D6's review criteria).
- **Rationale:** D6's costs before must be measured before the first change, and D5's per-test list is written where each test goes.
- **Applies to:** every card that removes a test

### Decision: classification results are errors

- **Decision:** `planglyph`'s `gitQueryError` returns an `error`, not a value of a type of its own:
  both callers return their error unchanged, and the callers of `Delta` branch on `errors.Is(err, ErrQuarryUnavailable)`, so the error is the package's answer.
  `burlerengine`'s `concludeHalf` returns its own `conclusion` type, since its callers act on it in several ways.
- **Rationale:** D2's criteria test the planglyph rule through `errors.Is` and `errors.As` on that error.
- **Applies to:** cards 11, 28

### Decision: no ratchet entry moves

- **Decision:** The rule moves shrink `internal/planglyph/delta.go`, `repo.go`, `internal/burlerengine/review.go` and `fix.go`, none of which `cmd/lym/filelength_test.go`'s `fileLengthRatchet` lists, so no ratchet entry changes.
- **Rationale:** D2's ratchet clause applies only to a listed file.
- **Applies to:** cards 11, 28

### Decision: aggregate goal — fewer test lines and tests per package

- **Decision:** Each package ends with fewer test lines than at the merge base and no more top-level tests, and `loomcli`'s and `planglyph`'s `tier1` git calls do not rise (D1, D4).
  The cards that cut and their minimum line budgets, by package:
  - `loomcli`: cards 2–5, the tier0 folds, at least 2500 lines together; cards 6–8, about 400 lines; card 9, the rest. Card 1 moves lines and cuts none.
  - `planglyph`: card 12, at least 600 lines; card 13, the rest; cards 10 and 11 cut a little and add the classification table.
  - `planparser`: card 15, at least 1500 lines; card 16, at least 700; card 17, the rest.
  - `loomrecipe`: cards 19 and 20, at least 600 lines together; card 21, at least 500; card 22, the rest.
  - `loomengine`: cards 24 and 25, at least 800 lines together; card 26, the rest.
  - `burlerengine`: card 29, at least 800 lines; cards 30 and 31, at least 600 together; card 32, the rest; card 28 adds its table, and card 29 removes the outcome tables whose rows `TestConcludeHalf` holds.
  The tests the cards keep: the guards D5 names, `TestValidate_GoldenFixture_ZeroFindings`, `TestParentAsks_KeptCopiesAcrossProcesses`, the `tier3` and loomcli `tier2` tests, every export another package's tests call, and each new table and flow.
  Card 33 measures the figures after; a figure that breaks the goal goes to the parent with the package and the figure, never folded outside that card's targets.
- **Rationale:** the record's D1 and D4 criteria; every fold card replaces tests with fewer rows over shared setup.
- **Applies to:** all cards

### Decision: tier0 budget

- **Decision:** Each card that creates or widens a `tier0` test states its seconds: the folds add 0 seconds over the tests they replace, the two new rule tables under 0.1 seconds each, and `TestValidate_Findings` about 2 seconds.
  The sum is under 3 seconds, inside the plan's 60-second budget.
- **Rationale:** the hub's plan tier0 budget line.
- **Applies to:** all cards

### Decision: texts naming moved or removed tests

- **Decision:** A card that moves or removes a test, test file, helper or fixture updates the comments, `doc.go` paragraphs, keep reasons, pattern backgrounds and `docs/research/no-fake-other-modules/` rows that name it (D8), found with `grep -rn` for each name outside dated reports and `docs/benchmarks`.
  The files other text names stay with the tests named there: in `loomcli`, `bootstrap_test.go`, `landingdeps_test.go`, `validateprogress_test.go`, `cli_test.go`, `parity_test.go`, `stencilpins_test.go`, `driverlaunch_test.go`, `driverspec_test.go` and `smoke_driverstrand_test.go`;
  in `loomrecipe`, `coverage_guard_test.go`, `approveseam_test.go` and `interruptpolicy_meta_test.go`; in `loomengine`, `anomaly_test.go`; in `planparser`, `shape_test.go`'s `TestRefKindEnumMatchesAllRefKinds` and `TestLedgerCompleteness`.
- **Rationale:** a name left pointing at a deleted test misleads, and a stale allowlist entry fails its guard.
- **Applies to:** all cards
