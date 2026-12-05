# Language table: plans name a row; plan checks and loom fmt read rows

The plan checks, the citation check, the landing's fixer test-file cap and the `loom fmt` verb now take every language fact from the language table's rows.
A new unit test keeps a row's file-name literals inside the table and the code behind its kinds,
so adding a language is a new row in `internal/langtable/languages.yaml` and never a new extension branch in Go.
Behaviour for `go`, `none`, `dotnet` and `python` stays as it was, with two exceptions:
a plan may now name its language `dotnet` or `python`, and `loom fmt` refuses a non-Go file with a new message.

## What changed

**The plan group of a row.**
A row gains an optional `plan` group: `glyph_alphabet` (quarry's name for the alphabet), `test_files` (`name_suffixes`, `dir_suffixes`), `kind` and `formatter`.
An absent key reads as none.
The go row carries `go`, `_test.go`, the `go` plan kind and the `go-format` formatter.
The dotnet row carries `csharp`, its `Tests.cs`/`Test.cs` names and `Tests` directories, and the `csharp` plan kind.
`none` and `python` carry no plan group.
`langtable` declares the plan kinds (`none`, `go`, `csharp`) and the formatter kinds (`none`, `go-format`).
The parser refuses a glyph alphabet name that equals another row's name or that two rows share.

**A plan names a row.**
`Table.PlanRow` resolves a plan's `language:` by the row's name or its glyph alphabet's name, and an absent language names `go`.
So `csharp` and `dotnet` resolve to the same row.
`ParsePlan` resolves against the shipped table, and a test can hand the parse a table it parsed itself.
`Plan.Row`, `GlyphLanguage`, `GoToolchain` and the new `ResignsMembers` all read the resolved row.
Two parts written `csharp` and `dotnet` now join, because the join compares the two rows rather than the raw strings.
`plan-language-unrecognized` now fires on a name that matches no row, and its message lists every name a plan may give.

**Kinds and registries.**
`planKinds` in `internal/planparser/plankind.go` maps each plan kind to the code it turns on:
the Go toolchain checks, the method signature check among them, for `go`;
and for `csharp`, the rebinding of a re-signed member (`planglyph.RebindResigns`) and the batch boundary a re-sign draws (`batcher`).
`formatters` in `internal/loomcli/fmtverb.go` maps each formatter kind to its in-process formatter.
Each registry has a test that fails when a declared kind has no entry.

**The sites.**

- Plan-Review exemption and `Plan.IsTestFile` read the row's source extensions and test-file patterns.
- The pure and resolve-backed halves of `plan-language-mismatch` count a file toward the glyph row whose source extensions hold its extension.
  Their way forward names that row's glyph alphabet.
- The handle-malformed file-unit rule reads the plan's row's source extensions.
- The landing's fixer cap matches the plan's row's patterns on a recipe with a plan, and otherwise the union of every row that names patterns (`Table.IsAnyTestFile`).
  A row with no patterns, a plan that does not parse, and a language that names no row still read every path as a test file.
- The citation check counts a member glyph's unit file only when its extension belongs to a row with a glyph alphabet.
  Its Go package walk reads the go-packages rows' source extensions and fixture directories.
- `doc-go-unlisted` reads the go-packages rows' source extensions.
- `loom fmt` picks the row whose source extensions hold a file's extension, and formats with that row's formatter kind.
  It refuses a file of a row with no formatter (`Program.cs: lym ships no formatter for the dotnet language`),
  and a file of an extension no row holds (`notes.txt: no language row holds the extension ".txt", …`).

**The literal scan.**
`internal/langtable/literalscan_enforcement_test.go` walks every non-test Go file under `internal/` and `cmd/`.
It fails on a whole string literal equal to a row's source extension, shell guard extension, or build configuration base name or extension.
The exempt list sits in the test, one entry per path:
the table, each file that holds a registry entry or implements a kind (the gatecli scope and red-first files, the farm dependency files, the planparser and planglyph files of the `go` plan kind),
the scope kind packages, `internal/testkit/`, and lym's own Go tooling, including `modulePathOf` in `internal/gatecli/tierrun.go` by function.
A detector table pins what counts as a hit, and the allowlist fails on a stale entry.

**Texts.**
`docs/languages.md`, `PATTERN.md`, `pattern/PATTERN-language-table.md`, the plan spec, the C# plan spec, the plan checks spec, the plan overview stencil
and the `planparser`, `planglyph`, `loomcli` and `langtable` package docs now say a plan's language is a row's name or its glyph alphabet's name.
They also describe the plan group, the two new kinds and the scan.

## Design decisions

- A `Plan` built by hand, with no parse, resolves its language against the shipped table, so the many hand-built plans in tests keep reading an empty language as `go`.
  A parsed plan carries the table its parse was handed.
- The table's absent plan language is one exported constant, `langtable.AbsentPlanLanguage`, and the parse writes it for a plan with no `language:` key, as before.
- `Row.IsTestFile` reads every path as a test file for a row with no pattern, so the over-cover moves into the table.
  `Table.IsAnyTestFile` skips such rows, so `python` and `none` add nothing to the union.
- `CardCSharpSeeds` keeps no plan-kind gate.
  It parses through the plan's alphabet, and only the dotnet scope kind calls it, so gating it would change nothing a shipped row reaches.
- The mismatch findings now name the row and its extensions (`dotnet (.cs)`) where they named `C# (.cs)`.
  The way forward still names `csharp` or `go`, the rows' glyph alphabets.
- The citation and seam-test package walks are handed the shipped table at their call, as the landing's fixer cap is.

## Tests

- `langtable`: the plan facts and resolution of every plan language name, the test-file matchers and their union, and the parse refusals for an undeclared plan or formatter kind, a shared glyph alphabet and an alphabet named as another row.
- `planparser`: a plan naming `csharp`, `dotnet`, `go`, `none`, `python` or no language resolves to its row, with glyph checks off for `none` and `python`.
  A name no row carries is refused, and parts written `csharp` and `dotnet` join.
  A test hands the parse a table with an extra row of only `none` kinds and no glyph alphabet, and checks that its glyph checks are off and its paths stay uncanonicalized.
  The plan kind registry covers every kind, and every shipped glyph alphabet is one quarry's glyph parse implements.
- `loomcli`: the formatter registry covers every kind, and `loom fmt` refuses a `.cs` file and a `.txt` file, naming each.
- The existing plan, citation and landing tests keep their expectations; only the constructors they reach the matchers through changed.
- The file-length ratchet entries of `internal/loomcli/landingdeps.go` and `internal/planparser/validate.go` drop to their new, shorter lengths.

## Merge danger

**Door:** two-way
**Blast radius:** plans
