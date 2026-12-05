```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, what reads or describes it, and whether the diff leaves it right.

**Per change, the set found:**
- **Removed `planparser.IsTestFile`, `IsAnyLanguageTestFile`, `PlanLanguage`; renamed `planGoFormat` and `goRewrite`.** Covered. No caller, doc or spec still names them. Their callers (`fixcap_test.go`, `finalize_queue_integration_test.go`, `landingdeps.go`) are updated.
- **New `Plan.IsTestFile` and `langtable.Table.IsAnyTestFile`.** Covered. `planparser/doc.go`, `docs/languages.md` and the `fixerTestFileMatcher` comment are updated.
- **`plan-language-unrecognized`, now any row's name or glyph alphabet.** Covered. Updated: `loom-plan-checks-spec.md`, `loom-plan-spec.md`, `loom-plan-csharp-spec.md`, the `loom-block-plan-overview.md` stencil, `planparser/doc.go` and `validate_test.go` (python changed to cobol). The `.md` mentions of "under `language: csharp`" in `loom-plan-spec.md:14`, `loom-plan-checks-spec.md:33` and the `specs.go:26` comment stay true.
- **`plan-language-mismatch` now reads rows; its message changes from `C# (.cs)` to `dotnet (.cs)`.** Covered. The checks spec and the planglyph and planparser docs are updated. No test asserts the old text.
- **`lym loom fmt` reads rows, with new refusal and way-forward texts.** Partly covered.
  - Updated: `loomcli/doc.go`, the command's Long text, `fmtverb_test.go` and `docs/languages.md`.
  - Not updated: `docs/overview.md:1487-1489`, which still says fmt rewrites "each named `.go` file" and refuses a path "not a `.go` file".
  - Still true: the edit-directive stencils, `editdirective/doc.go` and `testkit/gofmt_test.go`, which name Go files only.
- **Citation glyph-unit acceptance moves from `.go`/`.cs` to a row with a glyph alphabet; the Go package walk reads rows.** Partly covered.
  - Updated: the code comments.
  - Not updated: `contracts/specs/loom-discussion-spec.md:92` still states the rule as "other than a `.go` or `.cs` one". This gives the same result on the shipped table but becomes wrong when a row is added.
  - `loomshed/doc.go` holds no such fact.
- **doc-go-unlisted reads the go-packages rows' extensions.** Covered. No doc pins `.go` there.
- **Plan and formatter kinds with their registries.** Covered: `docs/languages.md` table, `PATTERN-language-table.md` registry list and `langtable/doc.go`.
- **Literal scan and the PATTERN literal rule.** Partly covered.
  - The PATTERN.md line landed with the declared text, and the `## Literals` section of `pattern/PATTERN-language-table.md` was added.
  - That background says the exempt set, "each entry listed by path in the test", includes `internal/langtable`. The test lists no such entry: commit ef3f0a1eb dropped it as stale.
  - The exempt entries beyond D6's named files hold up. `gatecli/only.go` is gated by `cfg.GoExtras()` at `only.go:36`. The scankit allowlist's directory-prefix and exact-key rules (`scankit.go:246-254`) support the `/` and `#` keys.
- **File-length ratchet entries lowered.** Covered.
- **Commit messages.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for the forced edits above. Whether the unguarded `CardCSharpSeeds` is a departure is the handler's call.

**Findings:**

1. **LOW, consistency**, `docs/overview.md:1487-1489`.
   - Summary: the overview still describes `fmt` as rewriting `.go` files and refusing a path "not a `.go` file". The diff makes it pick the formatter from a language row and refuse an unheld extension, or a row without a formatter, with new messages.
   - Evidence: `docs/overview.md:1487-1489`; `internal/loomcli/fmtverb.go` hunk at diff 009, lines 124-133.
   - Fix: say fmt rewrites each named source file through its language row's formatter, and refuses a file of an extension no row holds or of a row with no formatter.

2. **LOW, consistency**, `contracts/specs/loom-discussion-spec.md:92`.
   - Summary: the citation glyph rule is spelled as "an existing file other than a `.go` or `.cs` one". `isMemberGlyph` now accepts a source file of any row with a glyph alphabet, so the spec will drift from the code at the next such row.
   - Evidence: `loom-discussion-spec.md:92`; `internal/loomshed/citations.go` hunk at diff 010, lines 56-69.
   - Fix: write "other than a source file of a language row with a glyph alphabet".

3. **LOW, consistency**, `pattern/PATTERN-language-table.md` (the `## Literals` section, bullet on the exempt set).
   - Summary: the background says every exempt entry is listed by path in the test, `internal/langtable` among them. `literalExemptions` holds no `internal/langtable` entry, because the stale check forced its removal.
   - Evidence: `pattern/PATTERN-language-table.md` `## Literals`; `internal/langtable/literalscan_enforcement_test.go:494-524` (diff 008, lines 494-524); commit ef3f0a1eb.
   - Fix: reword the bullet so the table itself is exempt by holding no literal (or as the test's own package), not as a listed entry, and keep the test as it is.

No throwaway repository was created.

Tool calls:
1. Grep for leftover references to the removed symbols and the old language-value lists in internal/, cmd/, contracts/, docs/ and pattern/: the manifest did not cover docs and specs.
2. Grep for `loom fmt` and fixer-cap descriptions in the docs and stencils: needed to find readers of the changed fmt and cap behaviour.
3. Grep for `.go`/`.cs` citation wording, the overview's plan-language mentions, and the scankit allowlist: the manifest lacked the spec texts and `Allowlist.Allowed`.
4. Read of `docs/overview.md` 1480-1495, `loom-discussion-spec.md` 85-96 and `scankit.go` `Allowed`: to confirm the stale texts and the allowlist key semantics.
5. Read of `gatecli/only.go`'s gate and callers: to confirm the exemption for that file sits behind the go extras kind.
6. Grep of `loomshed/doc.go` for language facts: to rule out a stale package doc.
