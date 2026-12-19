---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 leaves Plan to find out which loomcli candidates are decisions and which a loomcore row already decides, a fact the design rests on and the writer can settle now from the code"
    fix: "In D2's `internal/loomcli` bullet, replace `The candidates the exploration named, judged by the plan against each flow's assertions` and the sentence after it with one verdict per candidate, each with the evidence it rests on. Evidence read this round: the resume refusal is already decided by `loomcore.ResumeStepOf` and `loomcore.NoLiveDriverRefusal` (`internal/loomcore/driverstrand.go:42,66`, rows in `driverstrand_test.go`), so that candidate only loses its `loomcli` assertion and moves nothing. `internal/loomcore/aheadreads.go`, `landingreads.go`, `prepush.go` and `runnotices.go` hold Ahead-Await, landing, push and notice-subject rules; no `loomcore` file names the autonomy stamp that `notifystamp_integration_test.go` asserts (a grep of `internal/loomcore` for `autonomy` matched nothing). Unverified this round, and to be settled by the writer from the flows' assertions: whether the Ahead-Await and local-landing row choices, the parent-push settle rules and the first-seed-only pin rule are already rows in those files or are decisions still made in `loomcli`. For each candidate the record then states either that it moves into `loomcore` (naming the rule) or that a named `loomcore` function already decides it. Drop the clause that hands this judgement to the plan, and keep the Bound only for a move that would change behaviour."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D2
    summary: "D2's burlerengine function over the shuttle's classified outcome and the gate's answer omits the run-error branches, the fork audit and the ordered review-file reads that `concludeReview` and `concludeFix` decide over, so the extraction cannot keep today's behaviour as stated"
    fix: "In D2's `internal/burlerengine` bullet, name the facts and precedence the function keeps, as the planglyph bullet does: the run error classified by the caller with `errors.Is` into the package's own booleans (seat not stopped, which outranks not started; not started without a setup screen; requirements unmet, which counts only under a fix fan); then the outcome (not done returns the result with a nil error); then, for a fix, the fork-audit error, which outranks a failed gate; then the gate (failed review gate is an error naming its reason or findings, failed fix gate returns the gate with a nil error); and say that the function's result names which read is due next (`keepAssistReports`, `acceptReview`, `acceptedReview`), which the caller runs in today's order. Evidence: `internal/burlerengine/review.go:275-317`, `internal/burlerengine/fix.go:350-392`. In D5's third deletion class, add that burler's own branches over the run error stay tested as rows of that function. Add to the D2 criteria one row per branch above that broke before or guards a run's state, per the test-economy rule."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D6
    summary: "D6's cost figures come from a whole-package tier1 gate call that may be carried and then measures nothing, and the record names neither `--no-carry` nor any evidence that the call reached the tests, nor where its claims about `package_costs` are pinned"
    fix: "In D6, prescribe both cost calls as `lym gate test --tier 1 --no-carry` over the six packages (`lym gate test --help` documents `--no-carry` as running every tier even where its last green run covers the unchanged tree). Add that a figure counts only from a `package_costs` entry whose `latest.measured` and `latest.host` match the call and, for a package that holds `tier1` tests, whose `latest.processes` is non-zero, as the evidence the call reached the tests. Pin the tool facts D6 rests on: `lym gate report --help` states that `package_costs` gives each package's baseline and newest cost and that `--slug` keeps one slug's records; the `latest` entry carries `host` and `measured` (observed in `lym gate report --envelope` output this round); tier commands run with `-count=1` unless `gate.tiers.<tier>.test_cache` is set (`internal/gatecli/doc.go:676`), and a cached package stays unmeasured (`internal/gatecli/counters.go:385`). Extend the `Review: D6` criterion to check the non-zero processes figure and `--no-carry`."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#D4
    summary: "D2's criterion and D4 ask for a row per case the deleted tests asserted, per Validate finding and per prompt marker, rows the test-economy rule does not admit"
    fix: "The test-economy rule (`loom-fragment-test-economy.md`) says a table of many items need not hold a row for every item, and a case gets a row of its own only when it broke before or guards something critical. Change the D2 criterion `rows hold the cases the deleted tests asserted` to `rows hold each case that broke before or guards a record or run state, and the table reaches every branch of the function`. In D4's `internal/planparser` bullet change `each Validate finding becomes a row of one table` to `the Validate findings share one table, holding a row for a finding that broke before or guards a record`. In D4's `internal/burlerengine` bullet change `rows assert each marker's Go-filled value or Go-chosen fragment` to rows over the Go-filled values and chosen fragments, without a row per marker. Keep D5's past-finding rule as it stands."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D4
    summary: "The `stencilpins` flow shares no hub shape and enters through the unexported `seedAndCommitBootstrap`, so D4's fold rule and D2's bound give it no home that meets D4's exported-surface criterion"
    fix: "In D4's `internal/loomcli` `tier1` bullet, decide the `stencilpins` flow's outcome the way it does for `lintfamily`: either the first-seed-only pin rule moves into `loomcore` as a row and the flow is deleted, or the case becomes a step of a named family flow entered through a `lym loom` verb or a `loomCLI` wiring member, as `pattern/PATTERN-loom-core.md` lists. Evidence: `internal/loomcli/stencilpins_integration_test.go:27-47` builds a temp dir under `FABRIC_SKIP_GIT` and calls `c.seedAndCommitBootstrap`. This depends on F1's verdict for the pin candidate."
  - id: F6
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D2
    summary: "D2's planglyph function covers only Delta's answer, but `EncloseAt` applies the same captured-failure precedence inline, plus a length check"
    fix: "In D2's `internal/planglyph` bullet, name `EncloseAt` as a second caller of the same pure function, with the answer-length match as one more fact, so its precedence is no inline copy. Evidence: `internal/planglyph/repo.go:199-213` against `internal/planglyph/delta.go:40-47`."
  - id: F7
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D2
    summary: "The D2 criterion's `plain error` for a git failure does not say the git failure stays matchable, though today it is wrapped with %w and a kept test matches `exec.ErrNotFound` and `*gitexec.GitError` through it"
    fix: "In the D2 acceptance criterion on `planglyph`'s classification table, change `which yields a plain error` to `which yields an error that wraps the captured git failure, matchable with errors.Is and errors.As, and that errors.Is does not match to ErrQuarryUnavailable`. Evidence: `internal/planglyph/delta.go:42`, `internal/planglyph/repo.go:206`, and the `notStarted` and `killed` matchers in `internal/planglyph/delta_integration_test.go`."
  - id: F8
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D5
    summary: "D5 deletes a `testdata/glyphchain` subdirectory once no D4 leg reads it, but the kept tier0 glyphchain tests copy and read the whole fixture"
    fix: "In D5's helpers-and-fixtures bullet, change `once no leg of D4 reads it` to `once no kept test of the package reads it`. Evidence: `internal/planglyph/glyphchain_helper_test.go:314` copies `testdata/glyphchain` whole, and the tier0 `internal/planglyph/glyphchain_test.go` imports `example.com/glyphchain` packages."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#Constraints
    summary: "The Constraints snapshot gives planparser, loomrecipe and loomengine tier1 git calls and processes of 0, while D6 states such a package as having no tier1 test"
    fix: "In the Constraints snapshot table, write `no tier1 test` in the two tier1 columns of `planparser`, `loomrecipe` and `loomengine` in place of 0, matching D6."
---

### [BLOCKING] D2 hands Plan the research into which loomcli candidates move

**Location:** `_lym/discussion/decision-record.md`, D2, the `internal/loomcli` bullet.
**Issue:** The bullet lists candidates "judged by the plan against each flow's assertions" and lets a candidate a `loomcore` row already decides lose only its assertion.
Whether each candidate is a decision, and whether `loomcore` already holds it, is a fact about today's code, not a choice.
The rubric's deferred-research rule makes that a finding, and the facts are cheap to settle: the resume refusal is already `loomcore.ResumeStepOf` and `loomcore.NoLiveDriverRefusal`.
Until it is settled, the plan writer cannot tell whether `loomcli` production code changes at all, which drives D2's ratchet and new-file rules and F5.

### [MEDIUM] Burler's pure function omits the facts and order its mapping turns on

**Location:** `_lym/discussion/decision-record.md`, D2, the `internal/burlerengine` bullet.
**Issue:** `concludeReview` and `concludeFix` branch first on the run error (`ErrSeatNotStopped`, `ErrNotStarted` without `ErrSetupScreen`, `ErrRequirementsUnmet` under a fix fan), then on the outcome, a fork audit that outranks a failed gate, and the gate, and they interleave the assist-report copy and the review-file reads in a fixed order.
A function over only the outcome and the gate's answer cannot keep that, and D5's deletion of the shuttle's classification can sweep away the tests of burler's own run-error branches.
Raised by every lens; kept as one finding.

### [MEDIUM] D6's cost call can be carried and measure nothing

**Location:** `_lym/discussion/decision-record.md`, D6 and its `Review: D6` criterion.
**Issue:** The before call runs over an unchanged tree and the after call can follow a green batch gate over the same tree, so either can be carried, start no test binary and leave no `package_costs` entry that matches it.
The record names no `--no-carry` and no evidence that the call reached the tests, and its statements about `package_costs` and `--slug` carry no pin.
Raised by three lenses; kept as one finding.

### [MEDIUM] Rows asked per case, per finding and per marker

**Location:** `_lym/discussion/decision-record.md`, D4's `planparser` and `burlerengine` bullets and D2's criterion.
**Issue:** The test-economy rule admits a row of its own only for a case that broke before or guards something critical, and says a table need not hold a row for every item.
"Rows hold the cases the deleted tests asserted", "each `Validate` finding becomes a row" and a row per prompt marker carry today's narrow-case count into the tables.

### [MEDIUM] The stencil-pins flow has no home

**Location:** `_lym/discussion/decision-record.md`, D4, the `internal/loomcli` `tier1` bullet.
**Issue:** `TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly` uses no registered hub and enters below the surfaces `PATTERN-loom-core` admits.
D4 folds a single-case flow only into a family whose hub shape it shares, so if D2's bound keeps its rule in place, no outcome is defined. Raised by the interactions and walkthrough lenses.

### [LOW] EncloseAt keeps an inline copy of Delta's precedence

**Location:** `_lym/discussion/decision-record.md`, D2, the `internal/planglyph` bullet.
**Issue:** `EncloseAt` reads the same captured git failure ahead of quarry's error and adds a length check, and D2 names only `Delta`'s answer. Raised by three lenses.

### [LOW] The plain-error row does not keep the git failure matchable

**Location:** `_lym/discussion/decision-record.md`, the D2 criterion on `planglyph`'s classification table.
**Issue:** An extraction that returns a fresh error meets "a plain error" and breaks `errors.Is` and `errors.As` matching on the captured failure, which the kept hostile-git test relies on.

### [LOW] Fixture deletion rule ignores tier0 readers

**Location:** `_lym/discussion/decision-record.md`, D5.
**Issue:** The tier0 glyphchain tests copy the whole `testdata/glyphchain` tree, so "once no leg of D4 reads it" can delete a subdirectory a kept test reads.

### [LOW] Snapshot zeroes for packages with no tier1 test

**Location:** `_lym/discussion/decision-record.md`, Constraints.
**Issue:** The snapshot writes 0 where D6 asks for "no `tier1` test", and no call measured those zeroes.

## Rejected

- Walkthrough's finding that folding `notifystamp` into a family loses `t.Parallel` for the family: how a fold arranges serial steps is plan-level detail, and `PATTERN-test-speed`'s parallel rule, which the Constraints already cite, governs it.
- Bound-breaker's held claim that a test-cache hit is harmless: kept only as a pin inside F3, since the default `-count=1` holds unless a tier sets `test_cache`.
