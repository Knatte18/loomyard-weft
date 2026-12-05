---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/planparser/csharpseed.go#CardCSharpSeeds
    summary: "D3 puts C#'s seeds behind the csharp plan kind, but CardCSharpSeeds stays ungated and planKind has no field for seeds; gating it would change the seeds a go or none plan gives on a dotnet hub, against the goal's unchanged behaviour"
    fix: "The run's parent chooses one of two options. (a) Accept the gap: the parent records an Added after Discussion entry ruling that CardCSharpSeeds stays ungated because only the dotnet-projects scope kind calls it (internal/gatecli/scopekind.go:91), and the code stays as it is. (b) Build what D3 asks: add a `csharpSeeds bool` field to `planKind` in internal/planparser/plankind.go, set it for `langtable.PlanCSharp`, and make CardCSharpSeeds return nil when `plan.kind().csharpSeeds` is false. Under (b), a go or none plan on a dotnet hub then gives no seeds. Unverified: how `dotnetScope` treats an empty seed list on a --card call; I did not read `dotnetScope`."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1487
    summary: "The overview still says loom fmt rewrites each named `.go` file and refuses a path that is not a `.go` file; the verb now picks the formatter through a language row and refuses an extension no row holds or a row with no formatter"
    fix: "In docs/overview.md lines 1487-1489, replace the three fmt sentences with: `fmt <file>...` rewrites each named source file inside the worktree to its language's canonical formatting in-process, the language row whose source extensions hold the file's extension picking the formatter. It refuses the whole call and writes nothing. A named path that is missing, outside the worktree, of an extension no language row holds, of a row with no formatter, or unparsable triggers the refusal."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-discussion-spec.md:92
    summary: "The citation spec spells the glyph-unit rule as a file other than a `.go` or `.cs` one, while isMemberGlyph now accepts a source file of any language row with a glyph alphabet"
    fix: "In contracts/specs/loom-discussion-spec.md line 92, replace `and does not name an existing file other than a .go or .cs one.` (with its backticks) by `and does not name an existing file other than a source file of a language row with a glyph alphabet.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-language-table.md#Literals
    summary: "The Literals section says every exempt entry is listed by path in the test, internal/langtable among them, but literalExemptions holds no internal/langtable entry since its stale check refuses one"
    fix: "In pattern/PATTERN-language-table.md, section Literals, rewrite the exempt-set bullet as: Its exempt set, each entry listed by path in the test, is each file that holds a registry entry or implements a kind, the packages that implement a scope kind, `internal/testkit/`, and lym's own Go tooling; `internal/langtable` spells its facts only in its YAML file, so it needs no entry. Leave the test as it is."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:90
    summary: "The blast radius names plans alone, but the diff also changes lym loom fmt's refusals, the landing fixer's test-file cap and the discussion citation check"
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** plans` to `**Blast radius:** loom`, one word covering the plan checks, loom fmt, the Finalize fixer cap and the discussion checks."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/planparser/planlanguage_test.go#TestPlan_IsTestFileReadsItsRowsPatterns
    summary: "A narrow test whose go, csharp, dotnet and none rows the langtable files table of TestShipped_PlanFactsResolveEachPlanLanguage, TestFixerTestFileMatcher and TestFixCap_Exceeded already hold; only its rust row adds coverage"
    fix: "Delete TestPlan_IsTestFileReadsItsRowsPatterns from internal/planparser/planlanguage_test.go. In the ANameNoRowCarriesIsRefused subtest of the same file, after the Row check, add `if !plan.IsTestFile(\"src/lib.rs\") { t.Errorf(\"IsTestFile(%q) = false; want true for a language that names no row\", \"src/lib.rs\") }`. Unverified: that the moved assertion still fails once Plan.IsTestFile stops reading an unknown language as a test file; run it red once."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/fmtverb.go#planFormat
    summary: "loom fmt on an extensionless file such as Makefile refuses with a reason naming the empty extension \"\" rather than saying the file has none"
    fix: "In planFormat in internal/loomcli/fmtverb.go, before the RowOfSourceExtension lookup, add: when `extension == \"\"`, append `fmt.Sprintf(\"%s: has no extension, so no language row holds it and lym ships no formatter for it\", named)` to refused and continue."
---

### [MEDIUM] C# seeds are not behind the csharp plan kind

**Location:** `internal/planparser/csharpseed.go#CardCSharpSeeds`
**Issue:** D3 says the plan kind covers "C#'s seeds and resign targets".
The diff gates the resign targets on `ResignsMembers` (`internal/planglyph/resign.go`, `internal/batcher/boundary.go`), but `CardCSharpSeeds` runs for every plan, and `planKinds` holds no field for seeds.
The change description gives the writer's reason, that only the dotnet scope kind calls it.
No recorded entry or trailer licenses that departure.
Building the gate would change the seeds a `go` or `none` plan gives on a dotnet hub, which conflicts with the goal's "behaviour stays what it is today".
Choosing between D3 and the goal is the parent's call.

### [LOW] docs/overview.md still describes loom fmt as Go-only

**Location:** `docs/overview.md:1487`
**Issue:** Lines 1487–1489 say fmt rewrites "each named `.go` file" and refuses a path "not a `.go` file".
The diff replaces that refusal with the row-based ones: an extension no row holds, and a row with no formatter.

### [LOW] The citation spec pins `.go` and `.cs`

**Location:** `contracts/specs/loom-discussion-spec.md:92`
**Issue:** The spec says a member glyph's unit may name an existing file only when it is "a `.go` or `.cs` one".
`isMemberGlyph` now reads the rows, so the next row with a glyph alphabet would make the spec wrong.

### [LOW] PATTERN background lists internal/langtable as a listed exemption

**Location:** `pattern/PATTERN-language-table.md#Literals`
**Issue:** The bullet says the exempt set, "each entry listed by path in the test", includes `internal/langtable`.
`literalExemptions` holds no such entry: commit ef3f0a1eb dropped it because `RequireNoStale` refuses an entry that matches nothing.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:90`
**Issue:** The diff also changes `lym loom fmt`'s refusals, `fixerTestFileMatcher` for the Finalize fixer cap, and the discussion citation check in `internal/loomshed/citations.go`.
`plans` covers none of these.

### [LOW] Redundant narrow test of Plan.IsTestFile

**Location:** `internal/planparser/planlanguage_test.go#TestPlan_IsTestFileReadsItsRowsPatterns`
**Issue:** Other tests already pin its go, csharp, dotnet and none rows:
- the files table of `TestShipped_PlanFactsResolveEachPlanLanguage`, which tests `Row.IsTestFile`;
- `TestFixerTestFileMatcher`, which reaches `Plan.IsTestFile` through a parsed plan;
- `TestFixCap_Exceeded`'s matchers.

Only the unknown-language `rust` row is new coverage.

### [NIT] Empty extension named in the fmt refusal

**Location:** `internal/loomcli/fmtverb.go#planFormat`
**Issue:** `filepath.Ext("Makefile")` is `""`, so the refusal reads `no language row holds the extension ""`.
The refusal is correct; only its reason reads oddly.

## Rejected

- The `glyph-malformed` hint in `internal/planparser/validate.go` names `language: csharp` and parses with `glyph.CSharp`. These are lines the diff does not change, and the name is a row's glyph alphabet, which D6 does not scan.
- Door `two-way` while plans may now name `dotnet` or `python`. The plan writer's stencil still tells writers to set `csharp`. A revert would refuse only plans that use the new names, and those are written by a release that has this change, so I raise no door finding.
