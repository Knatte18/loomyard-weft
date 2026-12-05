# Language table: plan checks, citations and loom fmt read the rows

The plan checks, the citation check, the landing's fixer cap, the batch boundary and `lym loom fmt` now read the rows of `internal/langtable` instead of branching on language names and file extensions.
A tier0 scan keeps those literals inside the table and the code behind its kinds, so a next language is a row plus the glyph alphabet quarry supplies, not an extension branch.
Behaviour for `go`, `none`, `dotnet` and `python` is unchanged, except that a plan naming `dotnet` or `python` is now accepted.

## What changes

- A plan's front matter `language` names a row by the row's name or by its glyph alphabet's name.
  Today's `csharp` names the `dotnet` row, and an absent language names `go`.
  Readers compare the resolved row, so joined parts written `csharp` and `dotnet` count as one language.
  The table's parser refuses a glyph alphabet name that equals another row's name or that two rows share.
- Each row may carry a `plan` group: `glyph_alphabet`, `test_files` (`name_suffixes`, `dir_suffixes`), `kind` and `formatter`.
  A row without a glyph alphabet turns a plan's glyph checks off; `python` carries none yet.
- `internal/planparser/plankind.go` holds `planKinds`, the plan-check code behind each plan kind.
  `go` runs the checks that read Go source or the Go toolchain; `csharp` rebinds a re-signed member to its minted glyph and draws a batch boundary at a re-sign.
  `Plan.Row`, `Plan.IsTestFile`, `Plan.GoToolchain` and `Plan.ResignsMembers` replace the per-language switches in `planparser`, `planglyph` and `batcher`.
  `PlanLanguage`, `IsTestFile(language, path)` and `IsAnyLanguageTestFile` are gone.
- `lym loom fmt` picks the row whose source extensions hold a file's extension, and formats through `formatters` in `internal/loomcli/fmtverb.go`, keyed by formatter kind.
  It refuses a file of a row whose formatter kind is `none`, and a file of an extension no row holds, naming the language or extension and that lym ships no formatter for it.
- The landing's fixer cap (`fixerTestFileMatcher`) uses the plan's row's test-file patterns for a recipe with a plan, and the union of every row's otherwise.
  A row with no patterns reads every path as a test file and adds nothing to the union, as a `none` plan and a plan that does not parse did before.
- The citation check accepts as a glyph unit a file whose extension is a source extension of any row with a glyph alphabet.
  Its Go package walk reads the go-packages rows' source extensions and fixture directory,
  and `docgo.go`'s doc-go-unlisted check reads their source extensions.
- `internal/langtable/literalscan_enforcement_test.go` scans every non-test Go file under `internal/` and `cmd/` for a whole string literal equal to a row's source extension, shell guard extension or build-config name.
  Its exempt set is the table, each file that implements a kind, the scope-kind packages, `internal/testkit/` and lym's own Go tooling, each listed by path with a reason.
- The plan specs, the plan overview stencil, the parser's unrecognized-language message, `docs/languages.md` and `PATTERN-language-table.md` describe a plan's language as a row's name or its glyph alphabet's name, and document the plan group and its kinds.

quarry is untouched: a row's glyph alphabet name is quarry's own, and lym parses a plan's glyphs with it.
Python's glyph name, test-file patterns and plan kind wait for the quarry release that implements them.

## Design notes for review

- The plan keeps the table it was parsed against (`Plan.Languages`), and a plan built without a parse resolves against the shipped table.
- An unrecognized language, or one that names no row, runs the `none` plan kind and no glyph checks, and `checkLanguageRecognized` still reports it.

## To check by hand

- Several `planglyph` and `planparser` sites (`internal/planparser/targetdirs.go`, `internal/runplan/postbatch.go`, `internal/planglyph/handle.go`, `planglyph.go`, `donecheck.go`, `plangate.go`, `drift.go`) still branch on `Plan.GlyphLanguage()`, not on a plan kind.
  Confirm that is right for each; the C# card seeds in particular are not behind the `csharp` plan kind the way the re-sign rebind and batch boundary are.
- Run the tests of `internal/langtable`, `internal/planparser`, `internal/loomcli` and `internal/loomshed`.

## Merge danger

**Door:** two-way
**Blast radius:** langtable
