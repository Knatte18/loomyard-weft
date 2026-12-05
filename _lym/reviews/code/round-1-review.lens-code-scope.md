```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions** (the decision record alone is the answer key; it has no `Added after Discussion` entries):
- G1: give `planKind` a seeds field, set for the csharp plan kind.
- G2: `CardCSharpSeeds` returns nothing for a plan of another kind.
- G3: check how `dotnetScope` treats an empty seed list on a `--card` call, so that a go or none plan on a dotnet hub still scopes its cards.

**Changes → decision**
- C1, `internal/planparser/plankind.go`: adds the `seedsCSharp` field and sets it for `PlanCSharp` alone. Traces to G1.
- C2, `internal/planparser/csharpseed.go`: gates on `plan.kind().seedsCSharp`, changes the return to `(seeds, seeded)` and drops the nil-plan guard. Traces to G2.
  - The extra `seeded` return lets the caller tell "kind seeds nothing" apart from "no seeds", which G3 needs.
  - Dropping the nil guard is forced, because `kind()` now reads the receiver.
- C3, `internal/gatecli/scopekind.go` (`deriveDotnetScope`): on an unseeded `--card` call it runs whole and prints the reason. Traces to G3.
  - An empty seed list would reach `dotnetimpact.DeriveCards` and run no test, so running whole is how a go or none plan's cards still get tested.
- C4, `internal/gatecli/doc.go`: one added doc line. Forced by C3, since the package doc describes the dotnet `--card` behaviour.
- C5, `internal/planparser/csharpseed_test.go`: adds rows for a go plan and a no-language plan, and asserts `seeded`. Forced by C2.
- C6, `internal/gatecli/scopes_integration_test.go`: renames `writeCsharpCardPlan` to `writeCardPlan(language)` and adds a go-plan step. Forced by C3.

**Decision → changes**
- G1: C1.
- G2: C2 (and C5).
- G3: C3 (and C4, C6).

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built. The one choice to note is how G3 is read: "still scopes its cards" is met by running the cards whole rather than by narrowing them. A go plan's refs give no C# targets to narrow from, so whole is the only sound way to run them and still test something. I judge it in scope, not a finding.

Tool calls: none, since the context already held the decision record, both diff pieces, the commit message and the callee code.

No throwaway repositories were created.
