## Goal

```markdown
Part 3 of 3 of the language table, split from the Sketch `language-as-config` on the operator's word (2026-12-05).
It builds on parts 1 and 2, which made `internal/langtable` and moved the gate, landing, shell guard and farm onto it.

## Goal

The plan checks, citations, card seeds and `lym loom fmt` read the language table's rows,
and a tier0 scan keeps language literals inside the table and its adapters, so the next language cannot be added by an extension branch.
lym's behaviour for `go`, `none`, `dotnet` and `python` stays what it is today, bar plans naming `dotnet` or `python` being accepted.

## Operator decision (2026-12-05)

Adding a language is about one config entry, plus the glyph alphabet quarry supplies for it.
The design below was approved as the Sketch `language-as-config` and split into three darn tasks on the operator's word.

## Design

### A plan names a row (D1)

A plan's front matter `language` names a row by its name or by its glyph alphabet's name,
so the `csharp` of today's plans names the `dotnet` row, and an absent language reads as `go`.
Every reader compares the resolved row, never the raw front matter string, so joined parts written `csharp` and `dotnet` count as one language.
The table's parser refuses a glyph alphabet name that equals another row's name or that two rows share.

### The plan group of a row (D2)

Its glyph alphabet name as quarry spells it, its test-file patterns, its plan kind and its formatter kind,
each absent for a language whose plans have none.
The python row carries no test-file patterns until `python-plan-glyphs` sets them.

### Kinds and registries (D3)

- plan kind (`none`, `go`, `csharp`) in the plan checks, covering Go's toolchain checks and method signature check and C#'s seeds and resign targets;
  `go` also covers nested Go modules (`internal/planparser/nestedmodules.go`), the verify-package check (`internal/planparser/verifypackage.go`),
  the export-name and target-directory Go unit reads (`internal/planparser/exportname.go`, `internal/planparser/targetdirs.go`)
  and the reference checks of `internal/planglyph` (`buildenv.go`, `callercoverage.go`, `deleteorder.go`, `typesload.go`);
- formatter kind (`none`, `go-format`) in `lym loom fmt` (`internal/loomcli/fmtverb.go`).

`lym loom fmt` refuses a file of a row whose formatter kind is `none`, or of an extension no row holds,
naming the language or extension and that lym ships no formatter for it.

### The sites (D5)

- the plan checks and card seeds read the plan's row, through its front matter
  (`internal/planparser/`, `internal/planglyph/`, `internal/batcher/boundary.go`, `internal/runplan`);
- `lym loom fmt` reads the row whose source extensions hold a file's extension;
- the landing's fixer cap reads, for its test files, the plan's row's patterns for a recipe with a plan
  and the union of every row's patterns otherwise (`fixerTestFileMatcher` in `internal/loomcli/landingdeps.go`);
  a plan's row with no test-file patterns reads every path as a test file, as a `none` plan and a plan that does not parse do today,
  and adds nothing to the union;
- the citation check (`internal/loomshed/citations.go`) accepts as a glyph unit a file whose extension is a source extension of any row with a glyph alphabet,
  and keeps its Go package walk behind the go row's source extension and fixture directory, so a dotnet hub's record citations resolve as today;
- the doc-go-unlisted check of `internal/loomshed/docgo.go` reads the go-packages rows' source extensions.

### quarry stays as it is (D8)

A row's glyph alphabet name is quarry's own name for the alphabet, and lym parses a plan's glyphs with the row's alphabet.
quarry v0.4.0's glyph package implements `go` and `csharp` and refuses any other name; its extension map is internal and not exported,
so lym's rows carry their own source extensions.

### The literal scan (D6)

A tier0 test scans every non-test Go file under `internal/` and `cmd/` for a string literal equal to a row's source extension,
shell guard extension, or build-config base name or extension, such as `".go"`, `".cs"`, `".py"`, `"go.mod"` or `".csproj"`.
Its exempt set is `internal/langtable`, each file that holds a registry entry or implements a kind,
the packages that implement a scope kind (`internal/dotnetimpact`, `internal/pythonimpact`, `internal/impactset`), `internal/testkit/`,
and lym's own Go tooling (`internal/commentlint/`, `internal/testcover/`, `internal/failuretrace/`,
the go.mod reads of `internal/weaverengine/verify.go`, `internal/websterengine/verifygate.go` and `modulePathOf` in `internal/gatecli/tierrun.go`),
each listed by package-qualified path in the test.
Row names are not scanned. The scan matches whole literals only.
It can follow the AST scans `internal/testkit/scankit` already serves.

### Plan texts

`contracts/specs/loom-plan-spec.md`, `contracts/specs/loom-plan-csharp-spec.md`, `contracts/stencils/loom/loom-block-plan-overview.md`
and the plan parser's unrecognized-language message say a plan's language is a language row's name or its glyph alphabet's name.
`docs/languages.md` gains the plan group and its kinds.

## Out of scope

- Python's glyph name, test-file patterns and plan kind, and the quarry bump: `python-plan-glyphs` does those once quarry tags v0.5.0.
- Any change to quarry, and any board entry.

## Acceptance criteria

- A tier0 test that a plan naming `csharp`, `dotnet`, `go` or no language resolves to the row it names,
  that a plan naming `python` resolves with glyph checks off, that a name no row carries is refused,
  and that joining parts written `csharp` and `dotnet` succeeds.
- In each package that holds a plan or formatter kind registry, a tier0 test fails when a declared kind has no entry there.
- A tier0 test hands the plan checks a parsed table with an extra row naming only `none` kinds and no glyph alphabet, and its glyph checks are off.
- A tier0 test that `lym loom fmt` refuses a file of a row whose formatter kind is `none` and a file of an extension no row holds, naming each.
- A tier0 test that every row's glyph alphabet name is one quarry's glyph parse implements.
- The D6 scan fails on an added non-test file outside its exempt set that holds such a literal, and passes on the tree this task leaves.
- The existing plan, citation and landing tests pass with their expectations unchanged, bar the constructors and lookups they reach the table through.
- Review: the plan texts above name a plan's language as a row's name or its glyph alphabet's name.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - csharp-seeds-not-behind-plan-kind (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
