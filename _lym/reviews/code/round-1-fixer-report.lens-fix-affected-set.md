```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the set searches for F1, F4, F8 and F10, and checked each fix covers every member of its set.

**Findings I left unchecked by search:** F2, F3, F5, F6, F7 and F9. I checked them against the code already in context; none adds a member the fix misses.

**MEDIUM: F4's Property case misses the assembly-level form.**
- **Changed text:** `internal/dotnetimpact/source.go`, the `addTraits` case for `Property`, and the custom-category detection.
- **Problem:** `[assembly: Property("Category", "Slow")]` gives every test the category, the same way `[assembly: Category("Slow")]` does. The targeted-list check in `attributeList` only flags names in `categoryAttributes` (`Category`, `TestCategory`, `Trait`, `AssemblyTrait`), and the fix did not add `Property` to that list. A targeted list sets nothing else, so such a file leaves the categories known and empty. A `Category=Slow` tier then still drops every class.
- **Evidence:** in `source.go`, `categoryAttributes = []string{"Category", "TestCategory", "Trait", "AssemblyTrait"}`. `attributeList` returns early for a targeted list after only that check.

**MEDIUM: F1's renaming set misses names that come from data sources.**
- **Changed text:** `source.go`, the `namesTest` and `pendingRenamed` logic, and `namedTestAttributes`.
- **Problem:** the finding's set is "a test renamed so the runner's name differs from the source name". The fix covers only attribute arguments. NUnit `TestCaseData.SetName(...)` reached through `[TestCaseSource]`, `TestFixtureData.SetName(...)` through `[TestFixtureSource]`, and MSTest `[DynamicData(..., DynamicDataDisplayName = ...)]` rename tests the same way.
- **Concrete case:** `[TestCaseSource(nameof(D))] void M(int x)` gives the name `openName{"M", open}`. Under `Name=Custom`, `HasPrefix("custom", "m")` is false, so the result is a definite no and the class is dropped.
- **Partial cover:** `DynamicDataDisplayName` is not caught, since `namesTest` matches only `TestName` and `DisplayName`. Marking the attributes in `dataSourceAttributes` (`TestCaseSource`, `TestFixtureSource`) as renamed, and adding `DynamicData`, would cover these.
- **Evidence:** in `source.go`, `dataSourceAttributes` sets only `Unknown` traits (`addTraits`) and `pendingOpen` (`TestFixtureSource`), never `pendingRenamed`. In `filter.go`, `matchName` handles the open-name prefix test.

**F8 and F10: no stale site left.** None of the old per-class trimming wording remains in a source or doc file outside `_lym`, `.lym` and `.scratch`. The only doc line on the filter read is the rewritten `docs/dotnet-hub.md:77`. `internal/gateslot/template.yaml` was rewritten directly.

I created no throwaway repository.

Tool calls:
1. `grep` for the old per-class trimming wording across Go, Markdown and YAML files, to rerun the F8 site search, which my context did not cover repo-wide.
2. `grep` for every site describing the filter judgement, to rerun the F10 doc-site search repo-wide.
