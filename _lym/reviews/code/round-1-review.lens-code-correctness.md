```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I checked whether the changed code can give wrong results, especially by dropping a class that `dotnet test` would still run.

**Each function or branch, the case I ran, and the result**

- `parseFilter` / `filterTokens` / `parseCondition` / `unescapeFilter`:
  - `""` and whitespace give ok=false, so every class is kept. Correct.
  - `(Category=Slow` gives ok=false. Correct.
  - `Name=Run|Name=Area&amp;Category=Slow` parses as OR(Name=Run, AND(...)). Correct.
  - `FullyQualifiedName=Ns.Cases.Sum\(1\)` tokenizes as one condition and the value unescapes to `Ns.Cases.Sum(1)`. Correct.
  - `Name=a=b` has a second operator, so it is invalid and every class is kept. Correct (safe).
  - A trailing `\` is kept literally. Correct.
  - A bare `Plain` becomes `fullyqualifiedname~Plain`. Correct.
  - `a||b`: `operand` fails on `|`, so every class is kept. Correct.
- `filterNode.evaluate`: AND is the min and OR is the max over {No, Maybe, Yes}. Ran AND(Maybe, No) = No and OR(No, Maybe) = Maybe. Correct.
- `applyOperator`: `!=` with equal=Maybe gives Maybe, `!~` with contains=Yes gives No. Correct.
- `matchName`:
  - Open `ns.cases.sum` with `=ns.cases.sum(1)` gives prefix → Maybe. Correct.
  - Open with `~xyz` gives Maybe. Correct.
  - Closed `ns.plain.area` with `~ns.ms` gives No. Correct, but only if the source method name is the runner's name (see F1).
- `matchValues`: `Category!=Slow` with no categories gives Yes; `Category=Slow` with none gives No. This matches VSTest's multi-value rules. Correct.
- `classTests`:
  - A class with no test method gets an Unknown test. Correct.
  - `Derived : SlowBase` inherits Slow. Correct.
  - A partial class split across files: wrong (F2).
  - A class with its own tests plus a base outside the scan: wrong (F3).
  - `class Foo : Other.Foo`: `visited` already holds `Foo`, so the base is never walked. Wrong, folded into F3.
- `traits.with`: the union map is fresh and the appends do not alias. Correct.
- `TermsUnderFilter`:
  - An unparsable filter or a project with no classes returns `p.Terms`. Correct.
  - When every class fails, it returns nil and the module is dropped. Correct.
  - Duplicate terms from partial parts are compacted. Correct.
- `attribute` / `stringLiterals`:
  - `@"a"""` gives `a"`. Correct.
  - `"a\"b"` gives `a"b`. Correct.
  - `"a\n"` gives ok=false → Unknown. Correct (safe).
  - `"a" + "b"` gives ok=false → Unknown. Correct (safe).
  - `TestCase(1, Category="X")` sets `namesCategory` → Unknown. Correct.
- `addTraits`:
  - `Category("Slow")` adds to both properties. Correct.
  - `TestCategory("A","B")` adds both values. Correct.
  - `Trait("CATEGORY","x")` adds to `category`. Correct.
  - `Category(Cats.Slow)` gives Unknown. Correct.
  - `Property("Category","Slow")` gives no category and no Unknown. Wrong (F4).
- `typeDecl`:
  - `CustomCategories` for `: CategoryAttribute` or `[TraitDiscoverer]` is set. Correct.
  - An xUnit v3 `: Attribute, ITraitAttribute` type is not flagged. Wrong (F4).
  - Open for `Foo&lt;T&gt;` and for `[TestFixture(1)]`. Correct.
- `testMethod` Open: `M()` is closed, `M(int x)` and `M&lt;T&gt;()` are open. Correct.
- Assembly or module lists: `[assembly: Category("x")]` flags the file. Correct.
  - `[method: Category("x")]` is ignored: that branch returns early. Wrong only with `!=` filters; negligible, not raised.
- `#if` / `#else` branches: the lexer drops preprocessor lines, so attributes in both branches count (F5).
- `shareUnderTierFilter`:
  - A whole, noTests or empty share, or a command without `{filter}`, returns the share as is. Correct.
  - No filters returns the share. Correct.
  - Modules with nil terms (non-dotnet) are kept. Correct.
  - All projects dropped gives the stderr line and `noTests`. Correct.
  - The per-tier copy does not mutate the share's backing slice, which tiers of the group share. Correct.
- `narrowTiersByDir`:
  - With all projects dropped and no `SharedBuild`, the tier gets the empty share. `scopeInvocations` returns nil, so nothing runs. Correct, and it matches the documented rule.
  - With `SharedBuild`, `buildOnly` is set. Correct.
  - `cfg.Tier` errors cannot happen because `groupByDir` keeps only declared tiers. Correct.
- `testFilters` / `filterArgument`: the order is unchanged (caller filters, else the tier's filter, empties removed). Behaviour matches the old inline code. Correct.

**Findings**

- **F1 — MEDIUM, design** — `internal/dotnetimpact/filter.go:184` (`newTestCase`) and `internal/dotnetimpact/source.go:377-381`
  - Summary: a test's `Name` and `FullyQualifiedName` are taken as the source method name, but NUnit can rename a test. Examples: `[TestCase(..., TestName="X")]`, `TestCaseData.SetName(...)` from a `TestCaseSource`, and `[TestFixture(TestName=...)]` on the class side.
  - Effect: under `Name=X` or `FullyQualifiedName=Ns.C.X`, `matchName` returns No. Even for an open method, `HasPrefix("x","sum")` is false. So the class is dropped although the runner would select that test.
  - Evidence: `filter.go:275-289` (`matchName` open branch). `source.go:261-265` sets `namesCategory` only for `Category`/`Traits` identifiers, so `TestName` and data sources never make the name unknown.
- **F2 — MEDIUM, design** — `internal/dotnetimpact/narrow.go:93-95` and `filter.go:157-180` (`classTests`)
  - Summary: each part of a `partial` test class is judged alone. A part's tests miss the class-level categories and the test methods declared in the other parts, though both share one term, `FullyQualifiedName~Ns.Foo`.
  - Effect: suppose part A holds `[Test] M1` and part B holds `[Category("Slow")]` on the class. Under `Category=Slow`, part A's M1 gets No and part A is dropped, yet the runner runs M1. Likewise, if only one part is selected, the other part's tests are never seen.
  - Evidence: the parts become separate refs at `narrow.go:64-70`; `classTests` walks only `decl.TestMethods` and `decl.Traits` (`filter.go:163-166`).
- **F3 — MEDIUM, design** — `internal/dotnetimpact/filter.go:167-177` (`classTests`)
  - Summary: a class that shows its own tests but derives from a base outside the scanned sources is judged on its own tests only. The inherited tests, and any categories the outside base gives, are lost. An Unknown test is added only when the class shows no test at all.
  - Example: `class D : External.Fixture { [Test] void Own() {} }` under `Name=Inherited` or `Category=Slow` (where Slow is set on the external base) is dropped, but the runner would select it.
  - A base whose simple name equals the derived class's name (`class Foo : Other.Foo`) is never walked either, because `visited` is seeded with `decl.Name` at `filter.go:160`.
  - Fix: add an Unknown test whenever the base chain hits a name `byName` cannot resolve. That costs only a build.
- **F4 — LOW, design** — `internal/dotnetimpact/source.go:589` and `source.go:281-295`
  - Summary: some category sources are read as definite "no category".
  - The custom-type check sees only the first base name and `[TraitDiscoverer]`. An xUnit v3 custom trait attribute (`class SlowAttribute : Attribute, ITraitAttribute`, with no discoverer) is therefore not detected, although `doc.go` promises that "the scan declares a category or trait attribute type" makes categories unknown.
  - NUnit's `[Property("Category","Slow")]`, which the adapter reports as a category, is missed too.
  - Effect: either case is dropped under `Category=Slow`.
- **F5 — LOW, design** — the lexer drops preprocessor lines (`internal/dotnetimpact/lex.go:53`), so `classTests`' categories include attributes from both `#if` and `#else` branches.
  - Effect: `#if X [Category("A")] #else [Category("B")] #endif` under `Category!=A` gives No and the class is dropped, although a build without X runs it.

Tool calls:
1. `grep dropCovered` in `internal/gatecli/*.go` and grep for preprocessor handling in `internal/dotnetimpact/lex*.go`. My context lacked `dropCovered`, which I needed to judge the covers path when a filtered tier runs nothing, and the lexer's `#if` handling.

No throwaway repositories created.
