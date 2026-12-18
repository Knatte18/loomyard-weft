---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go#goPackagesScope
    summary: The unrun-test lines of a darn-write or code-burler-fix call exist only on the narrow scope-own path; a tree-scoped, high-risk, whole or green-narrowed call names fewer or none, and its pass then clears or shrinks the record the review reads.
    fix: "Tie the unrun-test naming of a --gate key whose configured scope is own (cfg.Gates[request.gate].Scope == gateslot.ScopeOwn, go scoper) to the change read from the parent merge base, not to the run derivation. (1) In internal/gatecli/scope.go goPackagesScope, read sc.changed and sc.changesRead with cardChanges for such a key before the fold.Whole early return and whatever highRiskChange says, and build the modules that unrunEditedTestLines and withEditedTiers read from the packages holding the changed _test.go files of sc.changed, not from the green-narrowed `changed` list (diffBaseGroups can take a whole-green ancestor base inside the branch, scope.go:893-895, which leaves out test files changed before it). callRunsTest already treats a run with no targets as holding every package (invocationHolds), so a whole or widened run still counts as running the test. (2) In computeScope's explicit-targets branch (scope.go, case len(request.targets) > 0), when request.gate names a key of scope own, read the change the same way so the darn tree-scoped command, which is the key's call followed by targets (internal/loomcore/treescope.go:32-33, live in this hub through darn.tree_scope tools: ./tools/...), still names the changed tests it leaves unrun. Unverified: which existing impactset or gatecli helper maps a worktree-relative changed file to its module dir and ./target; if none fits, leave the record untouched (do not call recordUnrunTests) for a tree-scoped targets arrival in internal/loomshed/verifygate.go instead, and name that bound in the change description. (3) Keep internal/gatecli/doc.go, stepsdoc.go and template.yaml true to whatever the code then does. Add the tree-scoped case as one step of TestGateTest_ScopeFlows in internal/gatecli/scopes_integration_test.go, calling --gate darn-write with an explicit target and asserting the unrun line."
  - id: F2
    severity: LOW
    class: scope
    origin: handler
    location: internal/shedrecipe/entries_burlerhalves_test.go#TestBurlerReviewEntry_RubricStencil
    summary: No test fails if reviewRubricNotes stops filling the unrun-tests note from the verify directory's record, the link Decision C adds between the gate and the review.
    fix: "Add a subtest FillsTheUnrunTestsNote to TestBurlerReviewEntry_RubricStencil beside FillsTheGateTiers: env := newTestEnv(t) (whose VerifyDir fixture_test.go:277 creates), write the record with verifytree.WriteUnrunTests(env.VerifyDir, []string{\"gate test: the change adds or edits tier2 tests in lib that this call does not run: TestLate\"}), seed the stencil \"Unrun:\\n{{.unrun_tests}}\\n\", run captureReview, and assert profile.Rubric equals \"Unrun:\\ngate test: the change adds or edits tier2 tests in lib that this call does not run: TestLate\\n\"."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-affected-set
    location: cmd/lym/testonlycode_linux_test.go:105
    summary: The repository's dead-code guard now names darn-guards, a key the shipped gate template leaves out, so any hub of this repository whose gate.gates lacks darn-guards refuses every --gate call (gatecore.PartitionOnlyTests) instead of only skipping the guard pass, as template.yaml:38 says.
    fix: "Choose one. (a) Accept the bound and say it where it binds: in pattern/PATTERN-test-only-code.md, after the line naming the marker, add that every hub of this repository declares gate.gates.darn-guards, since a marker naming an undeclared key refuses the gate. (b) Add darn-guards ({tiers: [0], scope: marked}) to the default gates of internal/gateslot/template.yaml and rewrite its line 38 comment, which turns the guard pass on for every new hub."
---

### [MEDIUM] Unrun-test record is cleared by calls that never computed it

**Location:** internal/gatecli/scope.go#goPackagesScope

**Issue:** Decision B and C ask that every changed test runs once or is named unrun, so the review sees it.
`unrunEditedTestLines` names tests only when `sc.changesRead` is set, which happens only for `--card` and on the `ownScope` block at the end of `goPackagesScope`.
Four live paths of a darn-write or code-burler-fix call never reach that block or reach it narrowed:
the darn tree-scoped command appends explicit targets (`internal/loomcore/treescope.go:32-33`), so `withGateScope` and `computeScope` return `scopeTargets`;
a `gate.risk.high_paths` match sets `ownScope` false (`scope.go:408`);
a whole fold returns before the block;
a whole-green ancestor base narrows `changed`, so test files changed before it fall outside `scopePackages`.
On each, the passing verify arrival calls `recordUnrunTests` with a log that names none or fewer, so `verifytree.WriteUnrunTests` removes or shrinks the record, and the rubric tells the reviewer `none` means the call named none.
The first case is live in this hub: `darn.yaml` sets `tree_scope` with `tools: ./tools/...`.
`doc.go` and `stepsdoc.go` state that a key of scope own names its unrun changed tests without these exceptions, and the change description names none of them.
Raised by the correctness and scope lenses; merged here.

### [LOW] Decision C's review wiring is untested

**Location:** internal/shedrecipe/entries_burlerhalves_test.go#TestBurlerReviewEntry_RubricStencil

**Issue:** The new tests pin the record's write (`TestVerifyGate_Scenario`) and the marker's render (`TestReadRubric`), but not the hop between them: `reviewRubricNotes` reading `env.VerifyDir`.
Dropping that read, or `entries_gate.go` passing `recordsUnrun` false, passes every test while the review again sees nothing, which is the break the board entry reports.
The existing `Fills…` subtests of `TestBurlerReviewEntry_RubricStencil` take the case as one more subtest.

### [LOW] darn-guards marker needs the key in every hub of this repository

**Location:** cmd/lym/testonlycode_linux_test.go:105

**Issue:** `PartitionOnlyTests` (`internal/gatecore/marked.go:62-75`) refuses any `--gate` call over a module holding a marker that names a key `gate.gates` lacks.
The template's default gates declare `upkeep` but not `darn-guards`, and its line 38 says a hub without the key runs no such pass.
This hub declares the key (`_bolt/_lym/config/gate.yaml:81-83`), so it is unaffected; a hub of this repository built from the template would refuse every gate call.

## Rejected

- Brief rubric lists "Changed tests left unrun" without the record, and the Bouncer fills no `unrun_tests` (code-scope 3, code-affected-set 1): the brief form by its own header holds only the dimension names, Do-not-flag heads and classes the seed and judge use, and every other dimension there also appears as a head without its body; the full rubric's header requires its dimension names be mirrored there. The record and its instruction reach the Code-Burler-Review reader through the full rubric, and the judge rules on findings that name the test and its call.
- Full rubric's header comment says it "carries no top-level stencil markers" (code-affected-set 3): the line is not in the diff and was already false at the base, which carried `amendment`, `review_base` and others.
- High-risk widening as its own finding (code-scope 2): the same defect as F1, merged there.

## Focus verdicts

- Record lifecycle: full pass records, a pass naming none clears, skip leaves, failed-alone run then full run records, empty tree-scoped command clears (correct, as a docs-only tree holds no test); the defect is F1.
- Log to record path: `printLine` writes the bare line, and the verify log takes the command's combined output, so `UnrunTestLines` matches a real call's line. Not a defect.
- Review consumption: see Rejected and F2.
- Printing for all scope forms: only `--card` and scope own set `changesRead`, so no other form prints; intended. Not a defect.
- Scope own: `mergedModules` is correct for zero, one and several modules; a non-go scoper runs scope own as diff and prints nothing; `--stop-on-fail` narrows `reached`, and the lines then name the tests the cut-off runs skip, which is correct. The doc statements miss F1's exceptions.
- Marker change: this hub declares darn-guards; F3 covers other hubs.
- Test coverage of Decision C: F2.
