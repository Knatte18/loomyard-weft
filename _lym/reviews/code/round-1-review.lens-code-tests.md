```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. `TermsUnderFilter` keeps a class when a filter condition could still match it ("maybe" verdict). This covers an unread property, an unparsable expression, a constant category argument, a data-source attribute, a custom category attribute type and an assembly-level category.
   - Pinned by `TestProject_TermsUnderFilter` rows `UnreadProperty_KeepsEvery`, `Unparsable_KeepsEvery`, `CustomCategoryAttributeType_KeepsEvery` and `AssemblyCategory_KeepsEvery`, plus the `Constant`, `Sourced` and `Remote` entries kept in the category rows (`internal/dotnetimpact/filter_test.go:503-569`).
2. A class with no visible test method, whose tests come from a base outside the scan, is kept.
   - Pinned by `Remote` in every row's `want`, for example `NameEqual_KeepsAClassShowingNoTest` (`filter_test.go:523-527`).
3. Categories inherited from a base class through the scanned sources.
   - Pinned by `Derived` in `CategoryEqual_ReadsNUnitXunitAndInheritedCategories` and its absence under `CategoryNotEqual_DropsClassesWhoseTestsCarryIt` (`filter_test.go:503-517`).
4. A parameterized method name is matched by its start only, and escaped parentheses parse. The second was a fix in commit 5f00a47.
   - Pinned by `FullyQualifiedNameEqual_MatchesParameterizedTestsByStart` (`filter_test.go:528-532`). Its `want` holds only `Cases`, so a parse failure, which keeps every class, would fail the row.
5. `&amp;` binds tighter than `|`, parentheses group, a bare value means `FullyQualifiedName~`, and names and values compare without regard to case.
   - Pinned by rows `AndBindsTighterThanOr`, `Parentheses_Group`, `BareValue_IsFullyQualifiedNameContains` and `category=slow` (`filter_test.go:533-547`).
6. A tier whose filter selects none of the selected classes runs no command, and the call prints why.
   - Pinned by the new step in `TestGateTest_ScopeFlows` (`internal/gatecli/scopes_integration_test.go:718-730`): `wantArgs` holds tier0's run alone, and the output is checked for the message.
7. A class whose fixture name the runner may extend (a generic class, a `TestFixture` with arguments, or `TestFixtureSource`) is matched by its start only.
   - Pinned by no test. See F1.
8. The call's own `--filter` replaces the tier's `filter` in `shareUnderTierFilter`.
   - Pinned by no test. See F2.
9. The shared-type rule runs before the filter is read, so a change reaching two projects keeps its tiers whole.
   - Pinned by no test. See F3.

**Findings**

- **F1 — MEDIUM — design** — `internal/dotnetimpact/source.go:580-582` and `internal/dotnetimpact/filter_test.go:480-490`
  - Summary: no test pins that a class whose name the runner may extend (generic, `TestFixture` with arguments, `TestFixtureSource`) has an open class name.
  - Why it matters: if `decl.Open` broke, a condition such as `FullyQualifiedName=Ns.G(1).M` or a `ClassName` condition would return a definite "no". The class's tests would be dropped and the change would land untested, the critical break the focus file names.
  - Evidence: `filterCorpus` holds no generic class, no `TestFixture(args)` class and no `TestFixtureSource` class. `TestParseSource` ignores `Open` through `ignoreFilterFacts` (`source_test.go:966-967`).
  - Fix: add one fixture-level open class, such as `[TestFixture(1)] class Fx { [Test] void M() { } }`, to `filterCorpus`. Assert it is kept under an `=` condition on its argument-extended full name, as a row of `TestProject_TermsUnderFilter`.
- **F2 — MEDIUM — design** — `internal/gatecli/dotnetscope.go:84-85`
  - Summary: no test pins that `shareUnderTierFilter` judges classes against the call's own `--filter` rather than the tier's `filter`.
  - Why it matters: if this broke, a call such as `-- --filter Category=Slow` on a tier with `filter: Category!=Slow` would drop the very classes the call asked to run.
  - Evidence: the existing `--filter` tests reach only `filterArgument` and command rendering (`tiers_unix_test.go:44-54`, `tiers_test.go:697`). The new gate step passes no `--filter` (`scopes_integration_test.go:718-730`).
  - Fix: in the new `TestGateTest_ScopeFlows` step, add one call with `-- --filter` that selects the class the tier filter excludes. Assert that tier1 runs the class term.
- **F3 — LOW — design** — `internal/gatecli/scope.go:748-754`
  - Summary: no test pins that the shared-type rule is read before the tier filter.
  - Why it matters: if the two steps were swapped, a filter that rules out one of two projects would narrow tier1 to the other project, where the rule asks for a whole run.
  - Evidence: the shared-type step writes its config through `writeFinalize` with no `filter` (`scopes_integration_test.go:748-758`). Swapping the order would leave it passing.
  - Fix: set a `filter` on tier1 in the shared-type step that rules out `Other.Tests.ShapeTests` but not `Lib.Tests.CircleTests`, and keep its assertion that tier1 runs whole.

No redundant tests: the diff adds one table test and one step in an existing broad test. No expected value is computed by the code under test: the `want` lists are literals. The new `IgnoreUnexported` and `IgnoreFields` options ignore only the new fields, so no existing assertion was loosened. I created no throwaway repositories.

Tool calls:
1. Grepped the gatecli and dotnetimpact tests for caller `--filter`, shared-type and open-class cases, to see whether an existing test pins behaviours 7–9. The manifest held no test files beyond the diff.
2. Read `scopes_integration_test.go:690-770` and `writeDotnet`, to see the config the shared-type step runs under. The diff showed only the added hunk.
