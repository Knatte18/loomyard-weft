# Name unrun nested Go modules, and end the farm-lost test race

Under `gate.scoper: none`, a test run never runs a nested Go module.
That is a module with its own `go.mod`, in a directory inside a tier's module, that the tier's `go.mod` replaces a module with.
It could therefore pass with those tests never run, and say nothing about it.
A whole run, or an explicit target at or under such a module, now prints a line on stderr.
The line names the unrun modules and says to set `gate.scoper` to `go` to run them.
Which tests run is unchanged.

Only the scope kind that sets the new `namesUnrunNestedModules` field, the one `none` uses, reads `go.mod` for this line.
Setting `gate.scoper` to `go` would be the wrong advice for the other scopers without Go's extras.

`TestPlaceTier_FarmRequestLostWithTheFarm` could hang until the test timeout through a race in its fake.
The fake's refusal now shows on one reading only, the redial signal drains every later line,
and a ten-second context makes a missed event fail the test.

A renamed file with no extension reaching `go test` as a package is already fixed on `main`.
This change adds the `TestCardPackages` row that pins it.

Closes #486
Closes #488
Closes #489

## To check

- Whether the unrun-module line reaches scopers other than `none`,
  in `nestedModuleDirs` (`internal/gatecli/nestedmodules.go`) and `scopeKinds` (`scopekind.go`).
  The code limits it to `none`, and no test asserts that another scoper prints nothing.
- Whether the farm-refusal case passes without refusal handling,
  in `TestPlaceTier_FarmRequestLostWithTheFarm` (`internal/gatecli/farmchoice_test.go`).
  The case failed when run with that handling disabled.
- Whether the `nestedModuleDirs` fix is untested,
  in `TestGateTest_ScopeFlows` (`internal/gatecli/scopes_integration_test.go`).
  Its new step failed when run with `namesUnrunNestedModules` removed.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
