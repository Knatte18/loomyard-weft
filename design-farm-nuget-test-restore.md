# Farm sends every package the test projects restore

`farm-nuget-test-restore` · Task · bug, farm, dotnet · running · Code-Burler-Review

## Seen (2026-12-04, farm-dotnet-warm-tree measurement on lym-csharp)

A tier2 .NET run on the farm (septim) restores the source projects but fails to restore the three test projects offline:
`NU1301` names api.nuget.org as unreachable, so a package the test projects need is not among the packages the farm run was sent.
The same run passes locally, 138 of 138.

## Idea

Find which packages the test projects' restore needs that the farm's package set leaves out, such as test SDK and adapter packages pulled in by `Microsoft.NET.Test.Sdk`,
and make the package set the hub sends cover every project the tier builds, test projects included.
Prove it with a tier2 `--host farm` run on lym-csharp that restores offline and passes.
