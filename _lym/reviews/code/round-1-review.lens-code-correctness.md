```yaml
lens: code-correctness
outcome: reported
```

Fork lens: code-correctness. I ran each function and branch the diff adds or changes through a concrete case. I found one NIT and no design defect.

**Functions and branches, with the case run and the result:**

- **`langtable.Row.IsTestFile`**
  - go row: `internal/x/foo.go` → false, `foo_test.go` → true.
  - dotnet row: `src/BarTests/data.json` → false (not a source extension), `src/BarTests/Baz.cs` → true, root-level `Baz.cs` (Dir `"."`) → false.
  - Rows with no pattern (none, python): every path → true.
  - The base-name suffix gives the same answer as the old whole-path `HasSuffix`. Correct.
- **`Table.PlanRow`**: `""` → go, `"go"` → go, `"csharp"` → dotnet through its alphabet, `"dotnet"` → dotnet, `"rust"` → not ok. A row with no alphabet never matches, since a non-empty language never equals `""`. Correct.
- **`Table.PlanLanguages`**: shipped table → go, none, dotnet, csharp, python. The go/go pair is not duplicated. Correct.
- **`Table.RowOfSourceExtension`**: `""` → no row (none's extension list is empty). `.cs` → dotnet. Correct.
- **`Table.IsAnyTestFile`**: `tests/test_app.py` → false, because python is skipped. `src/FooTests.cs` → true. Correct.
- **`FixtureDirsOf(ScopeGoPackages)`** → `[testdata]`. Correct.
- **`parsePlan`**: absent kind and formatter → none. Unknown `rust` → refused through `kindNamed`. Correct.
- **`checkGlyphAlphabets`**: go's alphabet `go` equals its own name → allowed, because the `other.Name != row.Name` guard skips the row itself. An alphabet two rows share → refused. An alphabet equal to another row's name, in either row order → refused, since the whole slice is searched. Correct.
- **`planparser.planLanguage`**: dotnet row → `glyph.Language("csharp")`, which equals `glyph.CSharp` (quarry v0.4.0 `glyph/glyph.go:17`). go → `"go"` == `glyph.Go` (`glyph.go:14`). A row with no alphabet, or no row → not ok. Correct.
- **`Plan.Languages`, `Row` and `kind`**
  - A hand-built plan has `languages` nil → shipped table.
  - A parsed plan holds `&languages`, the address of a parameter copy, which is safe.
  - A language naming no row → `PlanNone` entry.
  - Correct.
- **`GoToolchain` and `ResignsMembers`**: go and `""` → goToolchain. csharp and dotnet → resigns. none, python and rust → neither. These match the old `lang == glyph.Go` and `GlyphLanguage && !GoToolchain`. Correct.
- **`sameLanguage` and `checkJoinable`**: csharp and dotnet → same row. rust and rust → equal. rust and go → differ. Correct.
- **`parsePlanIn` `langOK`**: python → false, so no canonicalization. Before, python was unrecognized and also false. Correct.
- **`checkLanguageRecognized`**: `cobol` → one finding listing the names. `""` → go, no finding. Correct.
- **`checkLanguageMismatch`**:
  - go plan with `src/A.cs` alone → fires, naming dotnet (.cs) and the alphabet csharp.
  - go plan with `.cs` and `.go` → silent.
  - go plan with an extensionless target → nil, as before.
  - dotnet plan with `.go` alone → fires, naming go.
  - dotnet plan with an extensionless target → `continue`, as before.
  - `.py` target → skipped, since that row has no alphabet.
  - Equivalent to the old switch. Correct.
- **`checkHandleMalformed` file-unit rule**: go-kind row with unit `x.go` → `Ext == ".go"`, equivalent to `HasSuffix`. A dotnet plan has `goToolchain` false. Correct.
- **`isSourceTarget`**: csharp plan with a `.cs` unit → true. A go plan with a `.cs` unit → false, as before. Correct.
- **`Plan.IsTestFile`**: no row → true. none → true. go `foo.go` → false. Correct.
- **`fixerTestFileMatcher`**
  - A recipe with no plan → `Shipped().IsAnyTestFile`.
  - A parse error → true, as before.
  - A plan of `rust`, which parses but names no row → true, as before.
  - A python plan → true, as before.
  - Correct.
- **`planFormat`**
  - `notes.txt` → no-row refusal. `Program.cs` → dotnet with formatter none → refusal naming dotnet. `y.go` → `format.Source`.
  - A file named `.go` → `Ext == ".go"`, the same as the old `HasSuffix`.
  - Extensionless `Makefile` → refused, which is correct, but the reason reads `no language row holds the extension ""`. That is the NIT below.
- **`formatters` lookup**: a kind missing from the map → nil → the refusal "ships no formatter", which is safe. Correct.
- **`languageEvidence.note`, `noteListing` and `languageMismatchFindings`** (go plan only):
  - A `.go` symbol → `ownSeen` → nil.
  - A `.cs` symbol alone → fires.
  - A `.cs` path with no non-path target → silent. With a non-path target → fires.
  - Matches the old `goEvidence || !(csharpEvidence || (csharpPath && nonPathTarget))`.
  - `append(evidence.resolved, evidence.named...)` may alias the backing array, but `evidence` is not read again, so it is harmless.
  - Correct.
- **`RebindResigns` gate**: csharp → runs. go and none → nil, as before. Correct.
- **`csharpResignTargets` gate**: under go, `ParseRef` never yields `glyph.CSharp`. Under none it errors. So the new early return changes no result. Correct.
- **`isMemberGlyph`**: an existing `.go` or `.cs` unit file → true. `.py` → false, since that row has no alphabet. Same as before. Correct.
- **`goPackageDirs`**: skips `testdata`, and counts a file whose extension is `.go`. Equivalent to before. Correct.
- **`docgo` `codeDir`**: `path.Ext(scope)` is in `[.go]`, equivalent to `HasSuffix`. Correct.
- **Literal scan `languageLiterals` and the allowlist**
  - A literal inside a FuncDecl gets that function's name. A literal in a GenDecl gets `""`, so only a file-level exemption applies to it.
  - The directory keys use prefix match (`scankit.go:249`).
  - `tierrun.go#modulePathOf` is reached only after the file key misses.
  - Stale detection is through hit marking.
  - Correct.

**Findings:**

- NIT · design · `internal/loomcli/fmtverb.go:127`: `lym loom fmt` on a file with no extension, such as `Makefile`, refuses with the reason `no language row holds the extension "", so lym ships no formatter for it`. That names an empty extension, where the old reason was "not a .go file". The refusal is correct; only the wording is off. Evidence: the `extension := filepath.Ext(resolved)` / `RowOfSourceExtension` branch in diff 009, lines 124–128.

**Tool calls:**

1. `go env GOMODCACHE` plus greps of quarry's `glyph.Go`/`glyph.CSharp` constants, the go.mod quarry version, and scankit's `Allowed`. I needed the constants to confirm `glyph.Language(row.Plan.GlyphAlphabet)` equals the constants the code compares against, and `Allowed` to confirm the prefix and `#` key semantics. Neither was in the context.

I created no throwaway repositories.
