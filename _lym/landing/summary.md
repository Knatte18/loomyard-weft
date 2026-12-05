# C# card seeds follow the csharp plan kind

`planparser.CardCSharpSeeds` seeded C# targets from any plan's cards, whatever the plan's language.
Only the dotnet-projects scope kind called it, so behaviour was unchanged, but the seeding was not tied to the plan kind the language table names.
It now follows the csharp plan kind, like the plan checks do.

## What changes

- `planKind` in `internal/planparser/plankind.go` gains a `seedsCSharp` field, set for the csharp kind only.
- `CardCSharpSeeds` returns `(seeds, seeded)`.
  A plan whose language row's plan kind seeds no C#, such as a go plan or a plan with no language, yields `nil, false`.
  A csharp plan yields its seeds and `true`, as before.
  The function no longer accepts a nil plan: the old nil fallback is gone, and the plan kind lookup would panic on one.
  Its only non-test caller, `deriveDotnetScope`, passes a parsed plan.
- `deriveDotnetScope` in `internal/gatecli/scopekind.go` handles `seeded == false` on a `--card` call.
  An empty seed list would have run no test, so the scope falls back to whole.
  It prints `gate test: the scope falls back to whole: the plan's language "<name>" seeds no C# targets from its cards`.
  The name is the plan's resolved language row, or the language as written when it names no row.
  A go or none plan on a dotnet hub therefore still runs its tests on a `--card` call.
- The doc comments of `langtable.PlanKind`, `planKind`, `Plan.kind`, `docs/languages.md` and the `gatecli` package doc
  now say a plan kind covers the card-target seeding beside the plan checks.

## Tests

- `TestCardCSharpSeeds` gains a go plan case and a no-language plan case, both unseeded, and checks the `seeded` result in every case.
- `TestGateTest_DotnetScopes` gains a `--card` step with a go plan under dotnet, expecting a whole run and the fallback line.
  Its card-plan helper takes the plan's language as a parameter.

## Design decisions

- Falling back to whole, rather than running nothing, keeps a `--card` call on a mixed hub testing something.
  The fallback line names the reason, so the wider run is not silent.
- The `seeded` result separates "no C# seeding for this plan" from "a csharp plan whose cards name no C# target".
  The second still reaches `dotnetScope` with an empty list, as before.

## To check by hand

Nothing was run by hand beyond the tests above.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
