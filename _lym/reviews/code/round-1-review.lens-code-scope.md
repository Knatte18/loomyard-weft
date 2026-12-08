```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** The record is a decision record alone. The `## Goal` has one point, and the record has no `Added after Discussion` entries.
- **G1:** under the dotnet scoper, a `diff_only` or low-risk narrowed tier whose test filter selects none of the selected classes should not build and discover nothing. That means evaluating each tier's VSTest filter (categories, traits, names) against the selected test classes before the run.

**Changes and what each traces to**
- **C1, judging the filter against the source.** `internal/dotnetimpact/filter.go` (new), plus the `source.go` fields and attribute parsing (`Open`, `Traits`, `CustomCategories`, `attribute`, `addTraits`, `stringLiterals`) and `narrow.go` (`Project.classes`, `classTests` wiring). Traces to G1: it is the "evaluate each tier's vstest filter … against the selected test classes" machinery.
- **C2, the per-tier skip in gatecli.** `dotnetscope.go` `shareUnderTierFilter` and `moduleTargets.project`, `scope.go` `narrowTiersByDir` wiring, and `tiers.go` `testFilters`, extracted from `filterArgument`. Traces to G1. Because it is wired only through `narrowTiersByDir`, it reaches only the `diff_only` and low-risk narrowing, as G1 bounds it. It also reads the call's `--filter` in place of the tier's filter; G1 covers that, because it is the filter the tier's run actually ANDs (`tiers.go:534-541`).
- **C3, trimming terms and dropping projects in a tier that still runs.** In `dotnetscope.go`, inside `shareUnderTierFilter`, a module keeps only `TermsUnderFilter`'s terms, and a project left with none is dropped even when other projects keep the tier running. This traces to G1 only in part: G1 asks to skip a tier whose filter excludes every selected class. Narrowing the term list of a tier that runs anyway is not asked for. See finding 1.
- **C4, docs.** `docs/dotnet-hub.md`, `internal/dotnetimpact/doc.go`, `internal/gatecli/doc.go` and `internal/gateslot/template.yaml`. Forced by C1 and C2.
- **C5, tests.** `filter_test.go` (new) and the `TestGateTest_ScopeFlows` step trace to G1. The `cmpopts.IgnoreUnexported(Project{})` changes in `derive_test.go`, `derive_integration_test.go` and `narrow_test.go` (commit 8bb098ba4), and `ignoreFilterFacts` in `source_test.go`, are forced by the new fields in C1.
- **C6, commit 5f00a47ef.** This escapes the parentheses in one `filter_test.go` row. It is a fix within C5, so it is forced.

**Decisions and the changes that build them**
- **G1:** built by C1 and C2, with C4 and C5 forced alongside. C3 goes beyond it.

**Findings**

1. **LOW, class `scope`.** Location: `internal/gatecli/dotnetscope.go`, `shareUnderTierFilter` (the loop that sets `module.terms = module.project.TermsUnderFilter(expression)` and drops empty modules).
   - **What it does:** the change narrows the class terms of a tier that still runs, and drops individual test projects from it, beyond the goal's ask.
   - **Why it matters:** the goal asks to skip a tier whose filter excludes every selected class, so that the tier pays no build. Trimming terms, and removing a project from a tier that keeps other projects, changes which `--filter` expression and which targets a running tier gets.
   - **Why it is a risk:** a wrong "no" in `TermsUnderFilter` now also silently drops classes from tiers that still run, not only from tiers that are skipped whole.
   - **Missing justification:** no `Pattern-Departure:` trailer or `Added after Discussion` entry licenses this. The summary presents it as part of the change ("drops the projects none of whose classes the filter may select, and trims the terms of the rest").
   - **Fix:** keep `share.modules` as it is whenever any module keeps a term, and return `tierScope{noTests: true}` only when every module's `TermsUnderFilter` is empty. Alternatively, the parent rules the per-project trim in scope.
   - **Evidence:** `internal/gatecli/dotnetscope.go:89-101` against the decision record's `## Goal`.

No other change lacks a trace, and G1 is built.

Tool calls: none. I created no throwaway repositories.
