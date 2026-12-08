```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced what each change in the diff forces outside the lines it touches.

**Per change, the set found:**

1. **`dotnetimpact.Project` gains an unexported `classes` field** (`narrow.go`).
   - Readers that compare it: `TestNarrow`, `TestDeriveCards` and `TestDeriveDiff`. All three switch to `cmpopts.IgnoreUnexported(Project{})`. Covered.
   - Outside the package, only `gatecli` `moduleTargets.project` (`scope.go:50`) holds a `Project`.
   - `gatecli` tests compare `moduleTargets` with `reflect.DeepEqual` (`scope_test.go:108`, `cardtiers_test.go:174`, `tiers_test.go:744`). Under the go scoper both sides hold a zero `project`, so the comparison is unaffected. Covered.
2. **`typeDecl` and `testMethod` gain `Open` and `Traits`; `sourceFile` gains `CustomCategories`** (`source.go`).
   - `TestParseSource` and `TestParseSource_TestMethods` ignore the new fields through `ignoreFilterFacts`. No other test compares these structs. Covered.
3. **New `TermsUnderFilter` and `classTests`.**
   - Called from production: `shareUnderTierFilter` and `narrow`. PATTERN-test-only-code is met.
   - `doc.go` describes `TermsUnderFilter`. Covered.
4. **`testFilters` extracted from `filterArgument`** (`tiers.go`).
   - Callers are `filterArgument` and `shareUnderTierFilter`. Behaviour is identical to the inlined code it replaces. Covered.
5. **`narrowTiersByDir` applies `shareUnderTierFilter`, with a new stderr line.**
   - The only caller is `narrowDiffOnlyTiers` (`scope.go:694`), the diff_only and low-risk path. The computed, `--base` and `--card` paths (`dotnetShare` via `dotnetScope` and `diffScopeByDir`) are untouched.
   - `importscope.go`'s shares carry no `terms`, so the filter step keeps them as they are.
   - Run planning (`tiers.go:178,192`, `scopeInvocations`) reads `noTests`, `SharedBuild` and `modules` as before.
   - Docs updated: `internal/gatecli/doc.go`, `internal/gateslot/template.yaml`, `docs/dotnet-hub.md`. Covered, with one gap in finding 1 below.
   - `docs/overview.md:1212,1223` describes only the computed, `--base` and `--card` narrowing and the low-risk rule, so it is not made stale. `countersdoc.go:62-65` still holds for the forms not narrowed by filter. Covered.
6. **Repository rules.**
   - PATTERN-file-length: `scope.go` is 998 lines, under the 1000 cap; `source.go` 674, `filter.go` 370, `tiers.go` 654, `dotnetscope.go` 294. Met.
   - PATTERN-sole-parsers: neither the VSTest filter expression nor C# source is a listed format. Not touched.
   - PATTERN-config-key-names: the new doc and comment text name `gate.tiers.&lt;tier&gt;.filter`, `gate.tiers.&lt;tier&gt;.diff_only` and `gate.tiers.&lt;tier&gt;.shared_build` in full. The new stderr line names no key. Met.
7. **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers appear in the range, and none is required: the answer key asks for no bug fix, and no check is loosened. The `IgnoreUnexported` and `IgnoreFields` options only skip new fields.
8. **Declared PATTERN changes.** The directive declares none, so nothing is owed.

**Findings:**

1. **LOW, consistency** — `docs/dotnet-hub.md:76-79` (diff piece 001, added lines).
   - The new paragraph says the tier's `filter` is read against the selected classes' source. The code reads the call's own `--filter` words in place of the tier's filter when the call gives any (`dotnetscope.go:84-85` via `testFilters`, `tiers.go:534-540`).
   - It also reads a filter only when the command holds `{filter}` (`dotnetscope.go:81`).
   - The doc states neither, though `internal/gatecli/doc.go` and `template.yaml` both state the `--filter` rule.
   - Fix: add that the call's own `--filter` replaces the tier's `filter` in that judgement.

No throwaway repositories created.

Tool calls:
1. Grep for users of `dotnetimpact.Project`, cmp/DeepEqual over `moduleTargets`, `typeDecl` test literals, doc mentions of the empty-filter behaviour, and `countersdoc.go:55-70`. The manifest held no callers or tests outside the diff.
2. `wc -l` of the changed files, `cmp` use in the gatecli tests, and the PATTERN-sole-parsers grep. Needed for the file-length cap and to check which comparisons read the new fields.
3. The PATTERN-sole-parsers list and the docs mentioning `diff_only`. Needed to judge sole-parser fit and to find other docs that describe the narrowing.
4. `docs/overview.md`'s `diff_only` and filter lines. Needed to check whether that doc went stale.
