```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's change set (fix-code-correctness lens).

One LOW finding.

**[LOW] `partialClass` joins types that only share a name** (`internal/dotnetimpact/filter.go#partialClass`, added for F2)
- **Summary:** `partialClass` treats every declaration with the same `qualifiedName` as a part of one partial class. That name leaves out type parameters, so `Foo` and `Foo<T>` in one namespace get joined. A category on one then counts for the other's tests, and a negative filter can wrongly drop a class.
- **Evidence:** `qualifiedName` (`changedtests.go:72`) joins `Namespace`, `Outer` and `Name`, and `typeDecl.Name` is "the type's name without its type parameters" (`source.go`). `partialClass` merges `Traits` across all such declarations without checking `Open` (type parameters) or a `partial` modifier.
- **Concrete case:** `[Category("A")] class FooTests<T> { }` plus `class FooTests { [Test] void M() { } }` in `namespace Ns`, under `Category!=A`.
  - `FooTests` gets category A from the generic type, so its one test evaluates to no and the class is dropped.
  - `dotnet test` would run `M`, which has no category.
  - Before the fix, `classTests` read only the declaration itself and kept the class.
- **Possible fix:** join only declarations whose type-parameter arity matches, or only those that carry `partial`. This is a rare shape for a test class, hence LOW.

Everything else I checked holds:
- **Lexer:** `atIfDirective` is bounds-safe, including `#if` at the end of the file.
- **Named arguments:** the `namesTest` check after `=` excludes `==`, since the lexer emits each `=` as its own token.
- **`Property` attribute:** the literal 2-argument case is taken before the generic unknown case, so a non-`Category` literal property adds nothing and a non-literal one makes categories unknown.
- **Base walk in `classTests`:**
  - A cyclic chain (`Foo : Bar`, `Bar : Foo`) ends.
  - `Foo : Other.Foo` with `Other.Foo` outside the scan adds the unknown test.
  - A diamond whose bases were all visited adds no unknown test, which is correct.
- **`newTestCase`:** a renamed method gives `fullName` `{class+".", open}`, and a renamed or open fixture gives `fullName == className`.
- **`shareUnderTierFilter`:** the `len(module.terms) == 0 ||` short-circuit never reads the zero `project`. The gatecli tier0 run after the change passed, so no unit caller depended on the old trimming.
- **Callers:** `lex` has one caller, `parseSource`, which was updated. `classTests` and `newTestCase` have no other callers.
- **Red checks:**
  - With all six dotnetimpact defects reinstated, nine subtests failed (10 failures counting the parent test). Every new or changed row was among them: Name=Nice, Category!=A, both Category=Slow rows, the ITrait row, Name=Inherited, FQN=Fx, Plain and FQN~Ns.Ms.
  - Both integration assertions (F6 at `scopes_integration_test.go:737/741`, F9 at `767/769`) failed with their defects in place.
- **Not covered by any test** (not a finding under the rubric): a fixture-level rename (`TestFixture(TestName = …)`) and MSTest's positional `TestMethod("x")`.

No throwaway repositories created. No further tool calls made: everything needed was already in context.
