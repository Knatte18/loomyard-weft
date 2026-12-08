# Skip a narrowed .NET test run whose filter selects no reached class

Under the `dotnet` scoper, a `gate.tiers.<tier>.diff_only` narrowing, or the low-risk narrowing on the `finalize` key,
ANDs the selected class terms with the tier's test filter.
When no selected class passes that filter, the run still built the project, started the test host and discovered no test.
Now the filter is read against the selected classes' source first, and such a test command is not started.

## What changes

- `dotnetimpact.Project` gains `TermsUnderFilter` (`internal/dotnetimpact/filter.go`),
  which returns the terms of the project's classes that a `dotnet test` filter expression may select.
  It parses `&` as binding tighter than `|`, parentheses as grouping, `\` as an escape,
  and a bare value as `FullyQualifiedName~value`.
  It reads conditions on `FullyQualifiedName`, `Name`, `ClassName`, `Category` and `TestCategory`,
  comparing without regard to case.
- The C# source scan records what that judgement needs (`internal/dotnetimpact/source.go`):
  - the categories from NUnit `Category` and `Property("Category", …)`, MSTest `TestCategory`
    and xUnit `Trait("Category", …)` attributes, read from string literal arguments;
  - whether the runner may extend a class or method name: a generic type or method, a method with parameters,
    a `TestFixture` with arguments or a `TestFixtureSource`;
  - whether an attribute argument or a data source may name a test or fixture, as NUnit's `TestName` does;
  - whether a type is `partial`, so the parts of a partial class are read as one class;
  - whether a file declares a category or trait attribute type, gives a category to a whole assembly or module,
    or holds an `#if`.
- `narrowTiersByDir` (`internal/gatecli/scope.go`) passes each tier's share through `shareUnderTierFilter`
  (`internal/gatecli/dotnetscope.go`).
  When the filter may select any class of any project in the share, the share runs unchanged.
  When it may select none, the tier runs no test, and the call prints a line naming the filter.
  A `gate.tiers.<tier>.shared_build` tier still runs its build.
- The filter read is the call's own `--filter`, else `gate.tiers.<tier>.filter`, and only when the command holds `{filter}`.
  `filterArgument` and the new step share this choice through `testFilters` (`internal/gatecli/tiers.go`).
- `internal/dotnetimpact/doc.go`, `internal/gatecli/doc.go`, `internal/gateslot/template.yaml`
  and `docs/dotnet-hub.md` describe the rule.

## Design decisions

- The evaluation is three-valued, and a class is dropped only on a definite "no" for every test.
  These count as a possible match:
  - a property other than the five above, or an expression that does not parse;
  - a category attribute with a non-literal argument, a data source, or a named argument about categories;
  - a test or fixture that an attribute or data source names;
  - the categories of a file holding an `#if`;
  - a class that shows no test method, or whose base lies outside the scanned sources.
- A wrong drop would skip tests on a landing, while a wrong keep costs one build, as before this change.
- A name the runner may extend, such as that of a parameterized test, is matched by its known start only.
- A declared custom category attribute type, or an assembly- or module-level category attribute,
  makes every class's categories unknown for that scan.
- A custom category attribute type declared outside the scanned sources is not seen,
  because the scan cannot tell it from any other attribute.
  The `dotnetimpact` package doc states this bound.
- `Category` reads NUnit's categories and xUnit's `Trait("Category", …)`.
  `TestCategory` reads NUnit's categories, MSTest's `TestCategory` and xUnit's `Trait("TestCategory", …)`.
  Categories on a base class count for the tests it passes to the selected class.
- Only the narrowing of a key of scope `all` applies this rule.
  The computed, `--base`, `--card` and `--diff` forms keep their rules.
  There a share that selects no test runs a tier without `shared_build` whole,
  so dropping every class would turn a small run into a whole one.
- The multi-project shared-type rule is applied before the filter,
  so a change reaching classes in two test projects keeps its tiers whole whatever their filters.

## Tests

- `TestProject_TermsUnderFilter` (`internal/dotnetimpact/filter_test.go`) covers most of the filter grammar
  and of the cases above that keep or drop a class.
  It has no row for `!~`, a named argument about categories or a module-level category attribute.
- The .NET step of `TestGateTest_ScopeFlows` covers a tier skipped by its filter,
  a call's own `--filter` replacing that filter, and the shared-type rule applying first.

## To check by hand

- No real .NET hub has run a narrowed landing with a category filter under this change.
- Check the assumed filter semantics against the NUnit, MSTest and xUnit adapters:
  case-insensitive property names and values, `&` above `|`, and trimmed conditions.

- Confirm that each handling below is enough to keep a class the runner would select:
  - a call's own `--filter` replaces the tier's filter (`shareUnderTierFilter`);
  - `Property("Category", …)` gives a category,
    and a base list naming `ITraitAttribute` or `PropertyAttribute` makes categories unknown
    (`internal/dotnetimpact/source.go`);
  - a class name the runner may extend, as with `[TestFixture(1)]`, is matched by its start;
  - the `partial` declarations of one fully qualified name are joined (`partialClass`);
  - a test or fixture named by an attribute argument or data source may match any name;
  - a base outside the scanned sources adds a test with unknown name and categories (`classTests`).

## Merge danger

**Door:** two-way
**Blast radius:** landing
