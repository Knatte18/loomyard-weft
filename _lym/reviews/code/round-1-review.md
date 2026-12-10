---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/lintfamily_integration_test.go#lintStepCommentsAndOverview
    summary: The fold drops the lint step that runs lint-pattern over an untouched overview with CRLF line endings, though the Goal keeps every step but those ts-loomcli-parent-push cut and D6 lets the fold cut only hub steps whose rules move to internal/loomcore.
    fix: "In lintStepCommentsAndOverview, after the ACleanTreeSucceeds subtest and before the write of wrapped.go that precedes BaseLintsTheWorkingTreeAgainstABaseCommit, restore the deleted step: write(\"PATTERN.md\", strings.ReplaceAll(committedOverview, \"\\n\", \"\\r\\n\")), then t.Run(\"AnUntouchedOverviewWithCRLFLineEndingsSucceeds\", ...) asserting that lint(t, \"lint-pattern\") returns exit code 0 and env.OK true, as the deleted lintcomments_integration_test.go did. Then delete the \"Steps dropped\" paragraph about it from _lym/landing/summary.md."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:37
    summary: The preamble says the fold saved few git processes, but the figures beside it show a rise from 15,587 to 16,334, so the wording claims a saving the figures contradict.
    fix: "In the preamble line that reads \"a hub copy starts two git processes, so the fold saved few, and the pairs the tests added moved into template builds,\", replace \"so the fold saved few\" with wording that states the rise, such as \"so sharing copies saved few, and the count rose by 747 because the pairs the tests added moved into template builds,\". Keep the README entry in docs/research/README.md, which already states the rise, in step."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md:1
    summary: The record's D11 criterion asks the change description to name which of D1 to D10 it carries, but neither the description nor any commit names them, and the rubric's tooling-names rule counts naming the decision record in the change description as a finding.
    fix: "Defer to the run's parent, who rules between two choices: accept the description without D-numbers, since the rubric forbids naming the decision record there; or add to _lym/landing/summary.md a line under \"What changes\" mapping each change to the decision it carries (D1, D6, D7, D8, D9 and D10), accepting the tooling-name exception the criterion asks for."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/readsfamily_pairhub_test.go#forgeRaddleRun
    summary: forgeRaddleRun lost its only caller when the raddle filing rows moved onto the records family's hub, so it is dead test code, and its hubforge.CopyHub call still counts toward the 325-site cap.
    fix: "Delete forgeRaddleRun and its doc comment from readsfamily_pairhub_test.go. Lower builderCallCap in internal/loomcli/builderbudget_test.go from 325 to 324, the count the deletion leaves; grep counted 325 call sites before the deletion. Update the 325 in _lym/landing/summary.md, in the report.md preamble and in the docs/research/README.md entry to match. Confirm the count with the tier0 test TestLoomcliTests_StayWithinTheBuilderCallCap."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/export_test.go#RunOwnerVerdict
    summary: The OwnerVerdict and RunOwnerVerdict re-exports lost their only user when the owner verdict test moved into package loomcli, so they are dead re-exports.
    fix: "Delete the OwnerVerdict type alias and the RunOwnerVerdict var, with their doc comments, from internal/loomcli/export_test.go. Keep DriftDepsAt, which driftwiring_test.go:93 still calls."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:1
    summary: Three claims of the change description are not borne out by the diff, about the shared driver registration, what the decision chain reads, and the trimmed loomcore-ruled hub steps.
    fix: "In _lym/landing/summary.md: (1) Under Registrations, replace \"The two tier2 driver tests copy a shared stub-provider registration ... so one template serves both\" with the fact that both build their registration through verbsStubProviderRegistration, whose claude config reads the stub path from LYM_SHUTTLE_CLAUDE, and that each copies its own template, loomcli-verbs-driver-bootstrap and loomcli-verbs-driver-strand. (2) Under Design decisions, replace \"the board file marks it a beam, which is what the decision chain reads\" with \"the decision chain follows the pairs' origin records and the hub's shortname, so the beam flag does not bear on it\", per hubgeom.OrchChain in internal/hubgeom/nearestlive.go:63. (3) Under Steps dropped, replace \"so their hub steps keep only what proves the wiring over real git and config\" with a statement that their hub steps are kept whole."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub
    summary: The doc comment says each step that commits or rewrites config the others read takes a copy of its own, but the drift verdict step commits drift records, and the landing and Go driver steps rewrite hub config, on the shared copy.
    fix: "Replace the doc comment's sentence \"Each step that commits, moves the branch or rewrites config the others read takes a copy of its own.\" with one that matches the code: the landing, drift verdict and Go driver steps write config or commit on the shared copy in an order no later step on that copy is hurt by, and the detached, arm, owner verdict, hardener, plan-review and risk budget steps take copies of their own."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/aheadawait_integration_test.go:9
    summary: The file header says each test shares one hub over its steps, but the ahead-await test now runs the drift re-capture over a hub of its own, and the parked-run merge test takes copies of its own.
    fix: "Replace the header line \"Each test shares one hub over its steps, which run in order and so are not parallel.\" with \"Each test runs its steps in order over one hub, and a step that needs a pending dependency or a fresh merge record takes a hub copy of its own.\""
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/smoke_helpers_test.go:196
    summary: The diff names LYM_SHUTTLE_CLAUDE as the constant verbsStubClaudeEnv, but claudeConfigWithBinary in the same file still spells the variable as a literal, so the name has two spellings.
    fix: "In claudeConfigWithBinary, change const binaryValue = \"binary: ${env:LYM_SHUTTLE_CLAUDE:-}\" to const binaryValue = \"binary: ${env:\" + verbsStubClaudeEnv + \":-}\". verbsStubClaudeEnv is a const in the same file, so the concatenation stays a const."
  - id: F10
    severity: LOW
    class: scope
    origin: handler
    location: internal/loomcli/pusherfamily_integration_test.go#pusherTask1Registration
    summary: pusherTask1Registration is a one-pair hub that differs from pairHubShape only in its pair's slug, so it adds a template build that D7's fewest-registrations rule does not need.
    fix: "Delete pusherTask1Registration. In TestPusher_SeamsOverAHubWithOnePair copy hubforge.CopyHub(t, pairHubShape), and replace every \"task1\" slug literal in the test with hubforge.TemplatePairSlug: the ResolveWorktree, startRunPusher, TargetOf and PusherFlags calls, the wanted targets and the ledger entry's Slug assertion. Unverified: that pairHubShape's anchor is \".\", as Shape{Anchor: \".\"} gave task1; the fixer reads pairHubShape's definition first and keeps the registration if the anchor differs."
  - id: F11
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/smoke_test.go:123
    summary: The diff renames subtests to CamelCase and rewords tier comments in smoke_test.go, smoke_prebootstrap_integration_test.go, smoke_driverstrand_test.go and smoke_helpers_test.go, edits that trace to no point of the Goal and that no traced change forces.
    fix: "Revert the subtest renames in smoke_test.go (the scenario names and the bootstrap lifecycle steps) and smoke_prebootstrap_integration_test.go, and the reworded \"Tier 1\" and \"tmux-tier\" comments in smoke_driverstrand_test.go and smoke_helpers_test.go, to their text at the merge base. Unverified: whether a repository lint forces these edits; if one does, keep them and name that lint in _lym/landing/summary.md instead."
---

### [MEDIUM] The fold drops the CRLF overview step of the lint family

**Location:** `internal/loomcli/lintfamily_integration_test.go#lintStepCommentsAndOverview`

**Issue:** The deleted `lintcomments_integration_test.go` held the step "an untouched overview with CRLF line endings succeeds", which runs `lint-pattern` over a CRLF `PATTERN.md`.
The new `lintStepCommentsAndOverview` leaves it out, and the change description lists it as dropped.
The Goal's Takes clause keeps "every step kept but those ts-loomcli-parent-push cut".
D6 lets the fold cut only the hub steps whose rules move to `internal/loomcore`.
This step is no hub step, and the row the description points at (`reads CRLF as LF`, `internal/pattern/projection_test.go:79`) sits in `internal/pattern` and tests the projection, not the verb.

### [MEDIUM] The preamble claims a saving that its own figures contradict

**Location:** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:37`

**Issue:** The new preamble lines state 16,334 git processes against 15,587 at the base, a rise of 747.
The next line explains it as "a hub copy starts two git processes, so the fold saved few", which reads as a small saving.
The `docs/research/README.md` entry states the rise correctly ("started 16,334 git processes against 15,587").

### [MEDIUM] D11 asks the description to name its decisions, which the rubric forbids

**Location:** `_lym/landing/summary.md:1`

**Issue:** The record's criterion "Review: D11, each task's change description names which of D1 to D10 it carries" goes unmet: the description and all six commit messages name no D-number.
The rubric's "Names of the tooling" bullet makes naming the decision record in the change description a finding.
Only the run's parent can settle which rule wins.

### [LOW] forgeRaddleRun is dead and counted in the cap

**Location:** `internal/loomcli/readsfamily_pairhub_test.go#forgeRaddleRun`

**Issue:** Its only caller was `TestRaddleRunFiling`, whose rows now run in `recordsRaddleRunFilingSteps` over the records family's hub copy.
A grep of `internal/loomcli` finds the definition alone.
Its `hubforge.CopyHub` call is one of the 325 sites the cap was set to.

### [LOW] Dead OwnerVerdict and RunOwnerVerdict re-exports

**Location:** `internal/loomcli/export_test.go#RunOwnerVerdict`

**Issue:** `ownercheck_integration_test.go` in package `loomcli_test` was their only user.
The owner verdict step now runs in package `loomcli` through `runOwnerVerdict` and `ownerVerdict` directly.
`DriftDepsAt` stays in use at `driftwiring_test.go:93`.

### [LOW] Three claims of the change description the diff does not bear out

**Location:** `_lym/landing/summary.md:1`

**Issue:** The description says the two tier2 driver tests copy "a shared stub-provider registration ... so one template serves both".
The diff instead builds two registrations with distinct keys and configs through one constructor (`integration_driverbootstrap_test.go`, `smoke_driverstrand_test.go`).
It says the beam hub's board file marking a beam "is what the decision chain reads".
But `decisionOrchChain` calls `hubgeom.OrchChain`, which follows the recorded parent worktrees and the hub's shortname (`internal/hubgeom/nearestlive.go:63-86`).
It also says the risk budget, tree scope, entry label and subject hub steps "keep only what proves the wiring", while every one of those steps is kept whole.

### [LOW] The wiring pair-hub test's doc comment misstates which steps take their own copy

**Location:** `internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub`

**Issue:** The doc says each step that commits or rewrites config the others read takes a copy of its own.
On the shared copy, though, `DriftVerdictRendersTheScopeRecord` commits drift records, `LandingSeamsFillPerRecipe` writes the language, darn and sampler config, and `GoDriverDepsCarryTheConfiguredNetworkWait` rewrites the fabric and gate config.

### [LOW] The await file header no longer matches its tests

**Location:** `internal/loomcli/aheadawait_integration_test.go:9`

**Issue:** The header still says each test shares one hub over its steps.
`DriftRecaptureAfterTheMerge` now runs over `newAwaitHub` of its own inside the ahead-await test.
In `parkedrun_integration_test.go`, `awaitRunOverOwnCopy` gives two steps their own copies.

### [LOW] LYM_SHUTTLE_CLAUDE spelled twice in one file

**Location:** `internal/loomcli/smoke_helpers_test.go:196`

**Issue:** The diff adds `verbsStubClaudeEnv = "LYM_SHUTTLE_CLAUDE"` at line 114.
Line 196, in the same file, keeps `const binaryValue = "binary: ${env:LYM_SHUTTLE_CLAUDE:-}"`.
PATTERN-code-conventions asks for one named constant per name that can go stale.

### [LOW] The pusher family's registration duplicates the one-pair hub shape

**Location:** `internal/loomcli/pusherfamily_integration_test.go#pusherTask1Registration`

**Issue:** `pusherTask1Registration` holds `Shape{Anchor: ".", Pairs: []string{"task1"}}`.
The rescue step it absorbed ran over `pairHubShape` before, and no step depends on the slug `task1` beyond its own literals.
D7 keeps as few registrations as the flows' distinct start states need, since each one is built once per binary.

### [LOW] Unrequested renames and comment rewording in the smoke files

**Location:** `internal/loomcli/smoke_test.go:123`

**Issue:** The scenario names in `smoke_test.go` and the subtest names in `smoke_prebootstrap_integration_test.go` move from prose to CamelCase.
The header and doc comments of `smoke_driverstrand_test.go` and `smoke_helpers_test.go` swap "Tier 1" and "tmux-tier" for other wording.
No Goal point asks for these edits, no traced change forces them, and no commit trailer explains them.

## Rejected

- The affected-set lens said `DriftDepsAt` has no user left; `internal/loomcli/driftwiring_test.go:93` still calls it, so F5 keeps only `OwnerVerdict` and `RunOwnerVerdict`.
- The affected-set lens's finding that commit 61ae7bc0e says "three pairs of small ones" where the diff merges one pair and one triple: the message cannot be changed without an amend, which this run refuses, and `_lym/landing/summary.md` states the merge correctly.
