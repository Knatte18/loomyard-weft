# C# card seeds follow the csharp plan kind

`csharp-seeds-by-plan-kind` · Note · enhancement, parsers, dotnet, gate

Depends on: [`language-table-plan`](design-language-table-plan.md)

## Seen (language-table-plan, Code-Review round 1, F1)

The `language-table-plan` record's D3 puts C#'s card seeds behind the csharp plan kind,
but `CardCSharpSeeds` stays ungated and `planKind` (`internal/planparser/plankind.go`) has no field for seeds.
Only the dotnet-projects scope kind calls it (`internal/gatecli/scopekind.go`), so behaviour is unchanged today.
The run accepted the gap to keep its goal of unchanged behaviour.

## Idea

Give `planKind` a seeds field set for the csharp plan kind, and have `CardCSharpSeeds` return nothing for another kind,
after checking how `dotnetScope` treats an empty seed list on a `--card` call, so a go or none plan on a dotnet hub still scopes its cards.
