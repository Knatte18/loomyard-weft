---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "The code now does what F1 asked: withChangedTests reads the change from the parent merge base for every scope-own call (narrow, high-risk, whole fold and explicit targets), and changedTestModules builds the modules from the changed _test.go files, so a green-ancestor base no longer drops a test changed before it. Part (3), keeping the docs true to the code, is left open: internal/gatecli/doc.go says the edited tier holds for explicit targets, which the code and stepsdoc.go deny, and the change description still says the packages come from the call's own derivation."
  - id: F2
    status: resolved
    answer: "FillsTheUnrunTestsNote in TestBurlerReviewEntry_RubricStencil writes the record with verifytree.WriteUnrunTests into env.VerifyDir and asserts the rendered rubric equals the record's line. If reviewRubricNotes stopped reading the record, the marker would render `none` and the subtest would fail."
  - id: F3
    status: open
    answer: "The ruling's premise holds in the code: gatecore.PartitionOnlyTests (internal/gatecore/marked.go:69-75) refuses a call when a //lym:only marker names a key gate.gates does not hold. The ruling leaves one thing to build, the sentence after the marker line in pattern/PATTERN-test-only-code.md, and the branch's file (lines 33-37) does not carry it."
findings:
  - id: F1
    carries: F1
    severity: LOW
    class: design
    location: internal/gatecli/doc.go:240
    summary: The code part of F1 is fixed, but two docs no longer match it. internal/gatecli/doc.go says a scope-own key takes the edited tier for explicit targets too, which computeScope and stepsdoc.go deny. internal/gateslot/template.yaml limits the naming to tests of another tier, though a green-narrowed share also names listed-tier tests outside it. The change description (_lym/landing/summary.md) still says the changed packages come from the call's own derivation.
    fix: "In internal/gatecli/doc.go, replace the two lines \"It takes the edited tier and names its unrun changed tests as a `--card` scope does, as the steps section states.\" and \"That holds whether the derivation narrows, widens to whole or takes explicit targets.\" with: \"It reads the change from the parent merge base whether the derivation narrows or widens to whole, or the call takes explicit targets, and names the changed tests it leaves unrun, as the steps section states.\" and \"It takes the edited tier unless the call takes explicit targets, and a `--guards` call over explicit targets names none.\" In internal/gateslot/template.yaml, in the darn-write and code-burler-fix clause, replace \"names each changed test of another tier it leaves unrun\" with \"names each changed test it leaves unrun\". In _lym/landing/summary.md, replace \"The changed packages come from the call's own derivation, and the changed files from the diff against the parent branch's merge base.\" with \"The packages and files both come from the diff against the parent branch's merge base, whatever the call's derivation narrowed to. Explicit targets, as in a tree-scoped call, run no tier1 beside them and still name the changed tests they leave unrun.\" In the same file, replace the design-decision bullet \"A scope-own call sets its scope's modules to the merged changed packages.\" with \"A scope-own call sets its scope's modules to the packages that hold a changed test file.\""
  - id: F2
    carries: F3
    severity: LOW
    class: consistency
    location: cmd/lym/testonlycode_linux_test.go:105
    summary: The marker on this line names darn-guards, and the ruling requires pattern/PATTERN-test-only-code.md to say that every hub of this repository must declare gate.gates.darn-guards. The branch does not add that sentence after the marker line (pattern/PATTERN-test-only-code.md:33).
    fix: "Per the arbiter ruling (\"Keep the darn-guards marker and leave darn-guards out of internal/gateslot/template.yaml's default gates. The fixer adds, after the marker line in pattern/PATTERN-test-only-code.md, that every hub of this repository declares gate.gates.darn-guards, since a marker naming an undeclared key refuses the gate.\"), in pattern/PATTERN-test-only-code.md insert a new line directly after \"The guard carries `//lym:only darn-guards upkeep`.\" reading: \"Every hub of this repository declares `gate.gates.darn-guards`, since a marker naming a key `gate.gates` does not hold refuses the gate.\" Leave the marker and internal/gateslot/template.yaml as they are."
---

### [LOW] Docs and the change description lag the F1 fix

**Location:** internal/gatecli/doc.go:240

**Issue:** For a `--gate` key of scope `own`, `withChangedTests` (internal/gatecli/changereach.go) now reads the change from the parent merge base on every path.
`goPackagesScope` calls it after the fold, whether the fold narrows or goes whole and whatever `highRiskChange` says, and `computeScope` calls it on the explicit-targets branch.
`changedTestModules` maps each changed `_test.go` to the deepest Go module holding it, so a test changed before a whole-green ancestor base stays in the modules.
I checked the cases the focus named:

- Narrow call: listed tiers run their own shares (`FoldGoScope` gives every listed tier a share), the edited tier runs over the changed test packages, and the other tiers' changed tests are named.
- Tree-scoped call with appended targets: the call takes the scopeTargets branch, runs no edited tier, and names the changed tests outside the targets. The new `TestGateTest_ScopeFlows` step pins this.
- `gate.risk.high_paths` match: `isOwnCall` ignores the risk widening, so the call still reads the change.
- Whole fold: the edited tier joins `sc.tiers` while the listed tiers run whole. `scanGuards` now keeps watched guard tests on a whole scope, which `TestScanGuards_AWholeScopeKeepsTheWatchedGuardTestsItsChangesLeaveAlone` pins.
- Whole-green ancestor inside the branch: the listed tier0 share narrows to the diff since the ancestor, so a tier0 test changed before the ancestor is named as left unrun by this call, although an earlier pass ran it. That is over-reporting, never hiding.

The record can be cleared or shrunk in three ways: a pass whose change cannot be read (logged at Warn, rare on a task branch), a darn-form arrival whose tree-scoped command is empty, and a later pass that names fewer tests.

The prose has not kept up with the code.
doc.go:240-241 says the scope-own key "takes the edited tier ... whether the derivation narrows, widens to whole or takes explicit targets".
The explicit-targets branch never calls `withEditedTiers`, and stepsdoc.go itself says "Explicit targets add no such run" and "Bound: a `--guards` call over explicit targets names none".
template.yaml says such a call "names each changed test of another tier", but the green-ancestor case names listed-tier tests too.
The change description's sentence that the changed packages come from the call's own derivation describes the code before the fix.

### [LOW] PATTERN-test-only-code lacks the darn-guards declaration the ruling requires

**Location:** cmd/lym/testonlycode_linux_test.go:105

**Issue:** The guard's marker is `//lym:only darn-guards upkeep`.
When a hub's `gate.gates` lacks `darn-guards`, `PartitionOnlyTests` refuses any call that partitions this module's marked tests, naming the guard.
This hub's `_bolt/_lym/config/gate.yaml` declares the key, so it is not affected.
The arbiter's ruling on round-1 F3 keeps the marker and the template unchanged, and requires one sentence after the marker line in pattern/PATTERN-test-only-code.md.
The branch's file still reads, after the marker line, "The guard pass runs it once a task's implementation is done, ...", with no declaration requirement.
The constraint that binds every other hub of this repository is therefore not stated anywhere.

## Focus departures

- "cmd/lym/testonlycode_linux_test.go names the darn-guards key ... what happens in a hub of this repository whose gate.gates lacks darn-guards": I settled the refusal by reading `gatecore.PartitionOnlyTests`. I did not drive it with a `lym gate test` run on a hub without the key, because that needs a second hub config, which a run may not write.
- I ran no `lym gate test` this round. I compiled the changed packages and ran `go vet -tags tier1` on `internal/gatecli` and `internal/shedrecipe`, and both passed. Whether the new tests pass is the verify gate's to report.
