```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each review proposal the fixer carried out as proposed (F1–F6, F8, F10) by finding a concrete case where the proposed change is wrong.

**MEDIUM — F2, `partialClass` in `internal/dotnetimpact/filter.go`**
- **The case:** `partialClass` joins every declaration with the same `qualifiedName`, but `typeDecl.Name` drops type parameters. So two unrelated classes `Foo` and `Foo<T>` in one namespace are joined as if they were parts of one partial class.
  - Example: `namespace Ns; class Foo { [Test] void M() { } }` plus `namespace Ns; [Category("Slow")] class Foo<T> { [Test] void N() { } }`.
  - `Foo`'s test `M` now carries `Slow` from `Foo<T>`, so under `Category!=Slow` the class `Foo` is dropped although `dotnet test` runs `Ns.Foo.M`.
- **Why it is a regression:** before the fix, `classTests` read `decl.Traits` alone, so this was a definite yes and the class was kept. That is the wrong-drop direction the design says it avoids. The joined `Base` from `Foo<T>` can likewise walk a base `Foo` does not have.
- **Evidence:** `partialClass` only skips a part when `qualifiedName(part) != class`. `qualifiedName` (`changedtests.go:72`) joins `Outer` and `Name`, and `Name` is "the type's name without its type parameters" (`source.go` `typeDecl.Name`).
- **Suggested change:** join only declarations that carry the `partial` modifier. The parser already reads modifiers through `hasModifier`, so a `Partial bool` on `typeDecl` would do it. Comparing type-parameter counts would also work.

**LOW — F4, `traitAttributeAncestors` check in `sourceParser.typeDecl` (`source.go`)**
- **The case:** every identifier between the type name and `{` is compared against `ITrait` and `Property` once an `Attribute` suffix is trimmed. So any domain type named `Property` in a base list or constraint sets `CustomCategories` for the whole scan.
  - Examples: `class PropertyTests : RepositoryTests<Property>`, or `where T : Property`.
- **Effect:** every class's categories become unknown, so no category filter can skip a tier for any change in that test project. It is a wrong keep, not a wrong drop, but it silently turns off the narrowing for a plausible domain name.
- **Evidence:** the loop added to `typeDecl` checks `slices.Contains(traitAttributeAncestors, strings.TrimSuffix(p.tokens[next].text, "Attribute"))` on every identifier token in the span.
- **Suggested change:** match `PropertyAttribute` and `ITraitAttribute` only with their full names, or only at base-list depth zero.

No other proposal yielded a breaking case:
- **F1:** an open empty name or `class.` prefix keeps under every operator.
- **F3:** an interface base now always keeps the class, which the review accepted as the cost.
- **F5, F6, F10:** the test and doc changes match the code.
- **F8:** a dotnet narrowed share holds more than one project only before the shared-type rule makes it whole, so leaving it unchanged loses nothing.

No throwaway repositories were created, and I made no further tool calls.
