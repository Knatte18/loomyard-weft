---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/impactset/targets.go#deriveTargetSet
    summary: A Go file the new embed scan cannot read or parse makes DeriveChangedTargets return a plain error, which gatecli turns into a refusal whose way forward, re-running the same command, cannot succeed.
    fix: "In internal/impactset/targets.go deriveTargetSet, when embedAssetTestPackages returns an error, return wholeTargets(resolvedBase, \"reading the embed directives and the tests that name them failed: \"+err.Error()), nil instead of the error, matching the NestedModules fallback a few lines above. In internal/impactset/assets.go eachGoFile, also skip an entry whose name starts with \"_\" or \".\", the files go/build ignores, so an editor lock file such as .#stencils.go no longer triggers the fallback. Add a sentence to the embedAssetTestPackages and DeriveChangedTargets doc comments saying an unreadable file widens the set to Whole. Unverified: whether a build-constraint filter is also wanted; a file excluded only by //go:build ignore still parses as valid Go and so does not hit the fallback."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecore/scope.go:457
    summary: Several descriptions of scope own and low-risk narrowing still say a key runs the changed packages alone, though a package whose tests name a changed file's embed variable now joins.
    fix: "Add the embed-test exception, worded as the diff words it at internal/gatecli/doc.go:241, to: the stderr line at internal/gatecore/scope.go:457 (for example: runs the changed packages alone, with each package whose tests name a changed embedded file's variable); the ScopeOwn doc at internal/gateslot/tiers.go:188; the doc comments at internal/gatecli/scope.go:272 and :281; the low-risk narrowing comment at internal/gateslot/template.yaml:77; and docs/overview.md:1448. If gatecore has a test pinning the exact stderr line, update its expected literal in the same change."
---

### [MEDIUM] An unparsable Go file turns the scope-own derivation into an unrecoverable refusal

**Location:** `internal/impactset/targets.go#deriveTargetSet`, with `internal/impactset/assets.go#eachGoFile`

**Issue:** `eachGoFile` parses every `*.go` entry of the embedding package and of each package whose tests import it, and returns any read or parse error.
`go list` reads only package clauses and imports, so a syntax error in a function body passes it, and `FindGuardTests` covers only test files of root-module packages.
A writer who adds a stencil fragment and slips a syntax error into `contracts/stencils/stencils.go` now gets `gate test: cannot derive the scope of the diff from <base>: impactset: parse ...; way forward: re-run the same command` (`internal/gatecli/scope.go:419-424`).
A re-run fails the same way.
Before the change the same call ran and reported the compile failure as a test failure.
The error also pre-empts the Whole fallback that `targetsFor` would return for, say, a changed `go.mod`.
Every other unreadable input in `deriveTargetSet` falls back to Whole with a reason, and this path should do the same.

### [LOW] Descriptions of scope own still say "the changed packages alone"

**Location:** `internal/gatecore/scope.go:457`

**Issue:** The diff updates `internal/gatecli/doc.go:241`, `internal/gateslot/template.yaml:37` and the impactset docs.
These sites still describe the old set:
- the stderr line printed on every narrowed scope-own call, at `internal/gatecore/scope.go:456-457`;
- the `ScopeOwn` doc at `internal/gateslot/tiers.go:188`;
- `internal/gatecli/scope.go:272` and `:281`;
- the low-risk narrowing text at `internal/gateslot/template.yaml:77` and `docs/overview.md:1448`.

The change description says the low-risk path gets the new selection too.
On a call where an embed-test package joins, the stderr line misreports what the call ran.

## Focus verdicts

- `assets.go` mapping: a change to a burler template file matches its own variable, such as `stencils.BurlerStepFix`, and `internal/burlerengine/template_test.go` names that variable through its unaliased `contracts/stencils` import, so `internal/burlerengine` joins.
  A new fragment file arrives with its `//go:embed` line in `stencils.go`, so `contracts/stencils` itself runs, and the template that gained the include selects `burlerengine`.
  This covers the issue's second failure.
- First failure, `cmd/lym` reachability guard: the diff adds nothing here, and needs nothing.
  At the review base `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` already carries `//lym:guard` and `//lym:only darn-guards upkeep` (`cmd/lym/testonlycode_linux_test.go:104-105`).
  The hub declares `darn-guards` (`_bolt/_lym/config/gate.yaml:81`), and `template.yaml:38` runs that call after Darn-Write's verify gate and in Weave before Code-Review.
  The change description says so, and the goal asked to check this, not to build it.
- Integration test: the subtest drives `DeriveChangedTargets` over a real repository.
  It asserts `./assets ./user`, with an aliased import that joins and a sibling package that names only the unchanged variable and stays out.
  Without the change the result is `./assets` alone, so the test fails.
  It is a subtest of the existing broad test, as the test-economy rule asks.
- `template.yaml` and `gatecli/doc.go`: consistent with the code; the remaining stale sites are F2.
- Over-selection and loosening: the scan runs only under `changedOnly`, for non-Go changed files, and only over packages that test-import the embedding package, and it adds only packages whose tests name a matched variable.
  The `targets_test.go` edit passes `nil` for the new parameter and keeps every expectation.

## Rejected

- code-correctness NIT on a quoted `//go:embed` pattern containing a space being split by `strings.Fields`: the fork did not raise it, and no embed directive in the repository uses one.
