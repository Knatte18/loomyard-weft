---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/gatecli/nestedmodules.go#nestedModuleDirs
    summary: The unrun-module reading and line key on !GoExtras, so dotnet, python, typescript and rust hubs are also told to set gate.scoper to go, beyond the record's none scoper and against the scopeKinds registry that decides when that way forward holds
    fix: "In internal/gatecli/scopekind.go add a bool field to scopeKind, such as namesUnrunNestedModules, documented as: a tier run names on stderr the Go modules nested in its module that it reaches and runs none of; set it to true on the langtable.ScopeWhole entry alone. In nestedModuleDirs (internal/gatecli/nestedmodules.go) read into unrun only when scopeKindOf(cfg).namesUnrunNestedModules holds, and leave both maps empty for every other row without Go's extras, as before the change. Reword nestedModuleDirs' doc comment (\"Under any other scoper they are unrun\") to name only the kind that sets the field, and keep doc.go:233-235 as it stands, since it already says the none scoper. scopeKindOf and scopeKinds are in package gatecli, so nestedmodules.go reaches them."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice_test.go#TestPlaceTier_FarmRequestLostWithTheFarm
    summary: The refusing fake's third and later readings are up on a connection newer than the request, so a lostBriefly that ignored a farmRefusal still passes the AKeptOffRunKeepsAPeerWhoseRefusalReachesTheReportLate case through its second reread tick
    fix: "In the refusing branch of the fake's farm func, make the default case (third reading on) return up unchanged, with a zero since, and drop refusedAt and its assignment in case 2; update the farmAfter field comment to: up on its first reading, refusing on its second, and up on the connection the request was made on from its third on, and the comment above the switch to match. With that, the normal order still reaches the refusal on lostBriefly's reread (farmchoice.go:278-291), while a lostBriefly that ignored the refusal sees only up readings no newer than the request and marks the peer. The periodic-read-first order still ends: awaitPeers waits on the refusal (farmchoice.go:414-424) and returns waited true once the third reading is up, and briefly(true) counts any up reading (farmchoice.go:266-267). Unverified: that decideRoute returns RouteWait for a kept-off run whose only peer refuses; the original hang this task fixes rests on that, but I did not read decideRoute. Also unverified that the case fails with the refusal branch of lostBriefly removed; check by removing errors.As(again.err, &refusal) locally and running the case."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/nestedmodules.go#nestedModuleDirs
    summary: The root-cause fix, nestedModuleDirs filling unrun under the none row, has no test; both new TestPlanTierRuns rows inject unrunNested by hand, so a nestedModuleDirs that went back to returning empty maps passes every test
    fix: "Add one assertion that drives nestedModuleDirs from a go.mod on disk under the none row: preferably a row in the existing broad flow test of runTest in internal/gatecli/scopes_integration_test.go with gate.scoper none, a root go.mod holding replace example.com/nested => ./nested and nested/go.mod, asserting the stderr line, or else one table row calling nestedModuleDirs with a t.TempDir() module and a none Config, asserting unrun equals {\".\": [\"nested\"]} and nested is empty. Unverified: that scopes_integration_test.go's fixtures can declare a none scoper; I read only that the file mentions nested modules."
---

# Code review, round 1

The diff makes the three changes the board entry asks for.
Under `none`, a whole run or an explicit target that reaches a replaced nested module prints one line per tier on stderr naming `gate.scoper` (#489).
`TestCardPackages` gains a Rename row with extensionless New sides, over the fix `9fbeb3d06` already on the base (#488).
The farm-lost test's fake no longer keeps a refusal that holds a kept-off run, the redial signal drains, and the test runs under a ten-second context (#486).

### [MEDIUM] The unrun-module line reaches every row without Go's extras

**Location:** `internal/gatecli/nestedmodules.go:30-33`, `:77-78`

**Issue:** The record asks for the line when the scoper is `none`.
The code switches on `cfg.GoExtras()`, so dotnet, python, typescript and rust hubs read `go.mod` too, and a hub among them with directory replaces would be told to set `gate.scoper` to `go`, which swaps its whole language row.
The repository already decides per scope kind when setting the scoper to `go` is a valid way forward: `guardsWayForwardSetsScoper` in `scopekind.go:44-46` is true for `ScopeWhole` alone, and the guards refusal at `tiers.go:271-276` reads it.
The change description states the wider reach deliberately, and no ruling or trailer covers it.
The doc at `doc.go:233` describes the `none` case only, so the doc and the code disagree until this is fixed.

### [MEDIUM] The refusing farm case no longer catches a lostBriefly that ignores a refusal

**Location:** `internal/gatecli/farmchoice_test.go:240-249`

**Issue:** `lostBriefly` rereads until `reportLag` plus `choicePeriod`, 201 ms, with a 200 ms ticker, so a second tick usually lands inside the deadline.
The fake now answers that tick with an up reading whose `since` is after the request, which `briefly(false)` counts as brief through `since.After(started)`.
The case named for a refusal that reaches the report late therefore passes whether or not `lostBriefly` honours the refusal.
The race fix does not need the newer connection: in the periodic-read-first order `awaitPeers` has waited, so any up reading counts.

### [MEDIUM] No test drives the root-cause fix in nestedModuleDirs

**Location:** `internal/gatecli/nestedmodules.go:28-54`

**Issue:** The `Root-Cause:` trailer names `nestedModuleDirs` returning an empty map under a row without Go's extras.
No test calls `nestedModuleDirs` or reaches it through `runTest` under `none`: both new `TestPlanTierRuns` rows set `scope.unrunNested` directly.
The bug broke a run's assurance before (#489), so by the test-economy rule it earns one assertion that would catch its return.

## Focus answers

- `unrunNestedLine`, `planTierRuns`, `nestedModuleDirs`: whole runs, explicit targets at, under and above a module (`./...` from the root reaches none, like `go test`), card, base and computed forms (all whole under `none`) print the line once per tier.
  `--guards`, `own`-scope `--gate` and the vet and no-tier refusals return before either print.
  A `-C` call holds an absolute dir and prints nothing, which is right since it runs in that dir.
  A tier whose command holds no `{targets}` prints nothing, matching the `go` row, which runs no nested module there either.
  A tier in another dir reads its own `go.mod`. No module that runs gets the line, and none prints twice.
- The plan is built before the green check and farm placement, so a cached-green or farm-placed run still prints the line, and no refusal of the plan follows it.
- An unreadable or unparsable `go.mod` under `none` is dropped silently, but the tier's own `go` command then fails on it, so no run passes with the module unnamed and untested. The green record still gets only `nested`, as before.
- The line names `gate.scoper` through `keyName(scoperKey)`, the full key `PATTERN-config-key-names` asks for; the record's `scoper: go` is that setting. The doc sentences match the code for `none`; see F1 for other rows.
- `farmchoice_test.go`: the race is gone for one early periodic read, and two early reads need a 400 ms delay before the failure's read; see F2 for what the refusing case still tests. Every wait in `awaitPeers` and `lostBriefly` watches `ctx`, and the fake only polls `back` without blocking.
- `cardpackages_test.go`: the fixture writes the extensionless files, the New sides go through the Rename branch of `CardPackages`, Old sides never reach the packages, and without `9fbeb3d06` the row would fail.

## Rejected

- Doc and code disagree on which rows print the line (lens:code-affected-set, LOW): the same defect as F1, whose fix brings the code back to the doc.
