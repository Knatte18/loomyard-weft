---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The fix joined every declaration of one qualified name, as proposed, but the self-check showed that joins `Foo` with an unrelated `Foo<T>` and can drop `Foo` under a negative category filter. typeDecl now records `Partial`, and partialClass joins only `partial` declarations."
  - id: F3
    disposition: fixed-differently
    reason: "Proposed: seed visited with nothing and mark bases by typeDecl identity. Made: visited is keyed by the walked class's qualified name, and a base candidate with the current class's own qualified name is dropped as a part of it. That keeps a cycle finite and treats the parts of a partial class as one, which per-declaration identity would not; `Foo : Other.Foo` still walks `Other.Foo`, or adds the unknown test when it is outside the scan."
  - id: F4
    disposition: fixed-differently
    reason: "Proposed: match ITraitAttribute or PropertyAttribute with or without the Attribute suffix. The self-check showed the short form flags any domain type named `Property` in a base list or constraint, which turns off category narrowing for the whole scan; a base list always spells the full name, so only the full names match. An assembly-level `Property` now also marks categories custom."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Proposed: set sourceFile.CustomCategories for a file with `#if`. That flag makes every class's categories unknown for the whole scan, so any `#if DEBUG` in any test file would turn off category narrowing for every class. Made: lex reports an `#if`, and parseSource marks the traits of every type and test method that file declares unknown, which covers the same defect and reaches derived classes through the base walk."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Proposed: a tier1 filter that rules out one of the two projects' classes. After F8 a share runs unchanged when any project keeps a class, so swapping the two steps would still leave tier1 whole and that test would pass. Made: the filter TestCategory=Slow rules out both projects' classes, so a swap turns tier1 into a no-test share, which the red check confirmed."
  - id: F10
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Commit `f28849c05` (dotnetimpact, F1, F2, F3, F4, F5, F7):
- F1: `testMethod` and `typeDecl` gain `Renamed`, set when a test-method or fixture attribute, or `DataRow`, takes a `TestName` or `DisplayName` named argument, or when `TestMethod`/`DataTestMethod` takes an argument.
  `newTestCase` takes the fixture and method declarations and gives a renamed method an open empty name, `class.` as its fully qualified start, and a renamed fixture open empty names.
- F2 (fixed differently, see frontmatter): `partialClass` joins the parts of a partial class for `classTests`, and the base walk joins the parts of each base.
- F3 (fixed differently): a base absent from the scan adds a test whose name and categories are unknown, and `visited` is keyed by qualified name.
  The `dotnetimpact` package doc states that such a class, including one whose first base is an interface outside the scan, is kept.
- F4 (fixed differently after the self-check): `addTraits` reads `Property("Category", x)` as NUnit's category, and any other non-literal `Property` as unknown. A base list naming `ITraitAttribute` or `PropertyAttribute` marks categories custom.
- F5: `filterCorpus` holds `Fx`, a `[TestFixture(1)]` class.
  Each row's `want` was recomputed by hand, and the new row `FullyQualifiedName=Ns.Fx\(1\).M` keeps `Fx`.
- F7 (fixed differently): `lex` returns whether the file holds an `#if`, and `parseSource` marks the categories of the file's types and test methods unknown.
- New rows in `TestProject_TermsUnderFilter`: `Property("Category", …)`, a partial class, `#if` branches, a renamed `TestCase`, a base outside the scan, and an `ITraitAttribute` type.
  Each row's extra files are now seed files, so their classes are selected.
  `ignoreFilterFacts` also ignores `Renamed`.

Commit `9cb86e881` (gate, F8, F10):
- F8: `shareUnderTierFilter` returns the share unchanged when any project's classes may pass the filter, and a no-test share only when none may.
  Its doc comment, `internal/gatecli/doc.go`, `internal/gateslot/template.yaml`, `docs/dotnet-hub.md` and `_lym/landing/summary.md` now say so.
- F10: `docs/dotnet-hub.md` says the call's own `--filter`, else the tier's `filter`, is read when the command holds `{filter}`.

Commit `9845ec4e7` (gatecli, F6, F9):
- F6: in the .NET step of `TestGateTest_ScopeFlows`, a call with `-- --filter FullyQualifiedName~CircleTests` runs tier1 over the class, its filter ANDed with the class term, and prints no skip line.
  `writeFinalize` gives both tiers `{args}` and takes tier1's filter.
- F9 (fixed differently): the shared-type sub-step sets tier1's filter to `TestCategory=Slow`, and tier1 still runs whole.

Commit `df1f98921` (dotnetimpact, self-check fixes of F1, F2, F4):
- `typeDecl.Partial`, and `partialClass` joins only `partial` declarations.
- A data source attribute (`TestCaseSource`, `TestFixtureSource`) and a `DynamicDataDisplayName` argument count as renaming a test, which changes the `Sourced` class's verdict in five rows.
- `Property` joins the assembly-level category attributes, and the base-list match uses full names.
- New rows: a non-partial class beside a generic class of the same name, and `[assembly: Property("Category", "Slow")]`.
- `TestParseSource`'s partial-class row expects `Partial: true`.
- `_lym/landing/summary.md` lists what the scan now records and what the new tests cover. `lym loom validate-description` passes.

### Red checks

- `TestProject_TermsUnderFilter`: seven defects were reinstated together: no method rename, no partial join, no unknown base test, `Property` read as `CategoryX`, no `ITrait`, no `pendingOpen` on the type, and no `#if` unknown.
  The Name=Nice, Category!=A, both new Category=Slow rows, the ITrait row, Name=Inherited, FQN=Fx\(1\).M, BareValue and FQN~Ns.Ms rows all failed. Restored, and the package gate is green.
- `TestProject_TermsUnderFilter`, after the self-check fixes: three defects were reinstated: no partial guard, no data-source rename, and no assembly `Property`.
  The Gen row, the AssemblyCategoryProperty row and the five rows that keep `Sourced` failed. Restored and green.
- `TestGateTest_ScopeFlows` (tier1, the dotnet step):
  - With `shareUnderTierFilter` reading no caller filter, the F6 assertions at lines 737 and 741 failed.
  - With the tier filter applied before the shared-type rule in `narrowTiersByDir`, the F9 assertions at lines 767 and 769 failed.
  Both breaks were restored and the step is green.

## Self-check

- fix-proposal, MEDIUM: `partialClass` joins `Foo` with an unrelated `Foo<T>`. Fixed differently than suggested: `typeDecl.Partial`, and only `partial` parts join (commit `df1f98921`).
- fix-code-correctness, LOW: the same `Foo`/`Foo<T>` join. Duplicate of the fix-proposal finding, fixed by the same change.
- fix-proposal, LOW: a domain type named `Property` in a base list marks the scan's categories custom. Fixed as proposed: full names only.
- fix-affected-set, MEDIUM: an assembly-level `Property("Category", …)` was not seen. Fixed: `Property` is now among the assembly-level category attributes.
- fix-affected-set, MEDIUM: a name given through a data source or `DynamicDataDisplayName` was not read as a rename. Fixed as proposed.
- fix-consistency, LOW: `_lym/landing/summary.md` did not list the scan's new facts and unsettled cases. Fixed.
- fix-consistency, LOW: the summary's Tests section did not list the new rows and integration calls. Fixed.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
