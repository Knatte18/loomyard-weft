```yaml
lens: code-tests
outcome: reported
```

My task: review this round's tests (code-tests lens) and say which test pins each critical behaviour the diff adds.

**Critical behaviours and the tests that pin them:**

1. **A `--card` call on a dotnet hub with a plan that isn't C# runs every tier whole.** Before this change it could pass an empty seed list on and run no test, so a pass would land code untested.
   - The new step in `TestGateTest_DotnetScopes` pins it, at `internal/gatecli/scopes_integration_test.go:683-692`. It checks the whole-scope arguments (`./...`) and the fallback line.
   - The fallback line is printed to `request.stderr`, but the harness's `g.stdout` captures stderr lines. Other fallback lines printed through `printLine(request.stderr, …)` are already asserted on `g.stdout` at lines 414 and 651. So the step checks the path it claims.
2. **`CardCSharpSeeds` returns nil and false for a plan whose kind is not csharp.** The two new rows of `TestCardCSharpSeeds` pin it: "a go plan seeds nothing" and "a plan with no language seeds nothing", at `internal/planparser/csharpseed_test.go:55-66`.
3. **A csharp plan still seeds, and `seeded` is true.** The existing rows of `TestCardCSharpSeeds` now also check `seeded` (lines 132-134). End to end, the existing step "--card under dotnet runs the project of the test class naming a card's member glyph target" pins it.

**Narrow tests:** none. The new `planparser` cases are rows in the existing table-driven test. The new `gatecli` case is one step inside the broad `TestGateTest_DotnetScopes`. Neither duplicates the other: one pins the plan-kind registry, the other the scope fallback that no `planparser` test reaches.

**Findings:** none.

Tool calls:
1. Searched `internal/gatecli/scopes_integration_test.go` for how `scopesHub.gate` wires stderr. My context lacked the harness body.
2. Searched the `gatecli` test files for where stdout and stderr buffers are wired, because the first search found nothing. It showed no merge directly; the conclusion above rests on the existing assertions at lines 414 and 651.

I created no throwaway repository.
