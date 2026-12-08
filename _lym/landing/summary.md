# Skip a narrowed .NET test run whose filter selects no changed class

Under the `dotnet` scoper, a `gate.tiers.<tier>.diff_only` narrowing, or the low-risk narrowing on the `finalize` key, ANDs the selected class terms with the tier's own `filter`.
When no selected class passes that filter, the run still built the project, started the test host and discovered no test.
Now the filter is read against the selected classes' source first, and such a run is not started.

## What changes

- `dotnetimpact.Project` gains `TermsUnderFilter`, which returns the terms of the project's classes that a `dotnet test` filter expression may select (`internal/dotnetimpact/filter.go`).
  It parses the VSTest grammar: `&` binds tighter than `|`, parentheses group, `\` escapes, and a bare value is `FullyQualifiedName~value`.
  It reads conditions on `FullyQualifiedName`, `Name`, `ClassName`, `Category` and `TestCategory`, comparing without regard to case.
  It drops a class only when every test the source shows for it fails the expression.
- The C# source scan records what that judgement needs (`internal/dotnetimpact/source.go`):
  - the categories that NUnit `Category`, MSTest `TestCategory` and xUnit `Trait("Category", …)` attributes give a class or test method, read from their string literal arguments;
  - whether a class or method name may be extended by the runner: a generic type or method, a method with parameters, a `TestFixture` with arguments or a `TestFixtureSource`;
  - whether a file declares a category attribute type or gives a category to a whole assembly or module.
- `narrowTiersByDir` (`internal/gatecli/scope.go`) passes each tier's share through `shareUnderTierFilter` (`internal/gatecli/dotnetscope.go`).
  That function drops the projects none of whose classes the filter may select, and trims the terms of the rest.
  A tier left with no project selects no test: it runs nothing, bar the shared build of a `gate.tiers.<tier>.shared_build` tier, and the call prints a line naming the filter.
- The filter read is the call's own `--filter` words, else `gate.tiers.<tier>.filter`, and only when the command holds `{filter}`.
  `filterArgument` and the new step share this choice through `testFilters` in `internal/gatecli/tiers.go`.
- `internal/dotnetimpact/doc.go`, `internal/gatecli/doc.go`, `internal/gateslot/template.yaml` and `docs/dotnet-hub.md` describe the rule.

## Design decisions

- The evaluation is three-valued, and only a definite "no" for every test drops a class.
  Anything the source does not settle counts as a possible match and keeps the class:
  a property other than the five above, an expression that does not parse, a category attribute whose argument is a constant, a data source attribute (`TestCaseSource`, `TestFixtureSource`), and a named argument about categories.
  So does a class that shows no test method, as one inheriting its tests from a base outside the scanned sources.
  A wrong drop would skip tests on a landing, while a wrong keep costs one build, as before this change.
- A name the runner may extend, such as an NUnit `TestCase` test whose fully qualified name carries its arguments, is matched by its known start only.
- A declared custom category attribute type, or an assembly- or module-level category attribute, makes every class's categories unknown for that scan.
  A custom category attribute type declared outside the scanned sources is not seen: the scan cannot tell it from any other attribute.
  The doc comment of `dotnetimpact` states this bound beside the closure's existing one, and the runs that stay whole catch such a case.
- `Category` reads NUnit's `Category` and xUnit's `Trait("Category", …)`.
  `TestCategory` reads NUnit's `Category`, MSTest's `TestCategory` and xUnit's `Trait("TestCategory", …)`.
  Categories on a base class count for the tests it passes to the selected class.
- Only the narrowing of a key of scope `all` applies the filter.
  The computed, `--base` and `--card` forms, and a `--diff` call, keep their rules unchanged.
  There a share that selects no test runs a tier without `shared_build` whole, so dropping every class would turn a small run into a whole one.
- The multi-project shared-type rule still reads the derivation before the filter, so a change reaching classes in two test projects keeps its tiers whole whatever their filters.

## Tests

- `TestProject_TermsUnderFilter` (`internal/dotnetimpact/filter_test.go`) covers each property, operator precedence, parentheses, a bare value, an unread property, an unparsable expression, parameterized and class-less tests, inherited categories, constant arguments, data sources, and the custom and assembly-level category cases.
- The .NET step of `TestGateTest_ScopeFlows` adds a `gate.tiers.<tier>.diff_only` tier with `filter: TestCategory=Slow` over a change whose one selected class has no category: that tier runs no command and the output names why.
- `TestNarrow`, `TestParseSource` and `TestParseSource_TestMethods` ignore the new fields, which the new test covers.

## To check by hand

- No real .NET hub has run a narrowed landing with a category filter under this change.
- The VSTest semantics assumed here: case-insensitive property names and values, `&` above `|`, and a trimmed condition.
  Check them against the adapters the hubs use, NUnit, MSTest and xUnit.

## Merge danger

**Door:** two-way
**Blast radius:** landing
