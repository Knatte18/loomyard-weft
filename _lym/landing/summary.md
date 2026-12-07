# Keep glyph alphabets behind their registries; ship a TypeScript lens set

Code that branches on one of quarry's glyph alphabets other than Go now sits only in `internal/planglyph/alphabet.go`'s `alphabetCodes` or in a plan kind's code in `internal/planparser/plankind.go`.
A new language row with a new alphabet then reaches every such branch through its registry entries, with no C#-only comparison left behind elsewhere.
A tier0 scan holds the rule, and a TypeScript lens set ships beside the Go, C# and Python sets.

## What changes

- **`glyph-malformed` hint** (`internal/planparser/validate.go`): a malformed `#` entry's detail now names every other language row whose glyph alphabet parses the entry, read from the plan's language table.
  Before, it named `language: csharp` alone, and only under a go plan.
  Now a python plan holding a C# member glyph gets the same hint, and a csharp or python plan holding a Go member glyph is pointed at `language: go`.
- **`rename-namespace-pair`** runs under a plan kind whose entry sets `slashFreeSelfNamesNoPath`.
  Today only the `csharp` kind does, so the findings are unchanged.
  The finding's detail names the plan's own `language:` value instead of a hard-coded `csharp`.
- **Minted-id parse**: `planparser.ParseMintedCSharpID` is gone.
  The `csharp` plan kind's entry carries the parse, and callers reach it through `Plan.ParseMintedID`, which returns an error under a kind with no parse of its own.
  `TargetHolds`'s fallback for a member glyph the plan's alphabet rejects now runs only under such a kind.
  Before, it parsed the member as C# under every glyph-language plan.
  The C# re-sign checks in `internal/planglyph/resign.go` take the plan and parse through it.
  So `alphabetCode`'s `resignAccepted` and `resignWay` take the plan as their first argument.
- **Batcher re-sign boundary** (`internal/batcher/boundary.go`): `csharpResignTargets` becomes `resignTargets` and reads `Plan.ResignsMembers` alone.
  It no longer parses each target and compares it with quarry's C# alphabet.
  Under a re-signing plan, every Edit re-sign target now counts.
  A target that is not a member glyph was already refused at the plan gate by `resign-not-member` or `glyph-malformed`, so a validated plan batches as before.
- **Alphabet scan** (`internal/planglyph/alphabetscan_enforcement_test.go`, tier0): this test fails when a non-test Go file under `internal/` or `cmd/` references `glyph.CSharp` or `glyph.Python`, under any import name.
  `alphabet.go` and `plankind.go` are exempt, each listed by path.
  A subtest fails when a language row names an alphabet, other than Go, that the scan's list lacks, so a future alphabet joins the scan.
  The Go constant stays unscanned, because quarry spells every path in the Go unit alphabet whatever the language.
- **TypeScript lens set** (`internal/lenses/sets/typescript.yaml`): replaces the error-handling, test-gaps, performance, api-design and concurrency lenses with TypeScript and vitest prose over the neutral base.
  A hub picks it with `lenses.lens_set: typescript`.
  The existing per-layer test loads every embedded set, so it loads this one too.
  It now also fails when one of the four shipped sets is missing.
- `PATTERN.md`'s `PATTERN-language-table` entry and its background state the glyph alphabet rule and the scan.

## Design decisions

- Plan-kind behaviour stays in data on `planKind`: a bool for the namespace check and a parse function for minted ids.
  This follows the existing `goToolchain` and `resignsMembers` fields, so `planKinds` stays the one registry.
- The re-sign code in `planglyph` gets the plan rather than a free function keyed by alphabet.
  So the C# parse has one home, in the csharp plan kind.
- The hint lists every matching row's alphabet name as a `language:` value, which `PlanRow` accepts as a row name.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
