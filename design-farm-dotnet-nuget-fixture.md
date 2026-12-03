# Farm test over a C# fixture with NuGet packages

`farm-dotnet-nuget-fixture` · Task · enhancement, farm, dotnet, testkit · draft

Depends on: [`farm-language-seam`](design-farm-language-seam.md)

## Seen (2026-12-03)

`farm-language-seam` gives the farm a .NET language: SDK provision, a NuGet cache on the farm,
and the packages `packages.lock.json` or `obj/project.assets.json` names sent from the hub's own cache.
The operator wants the farm tested with C# code and with NuGet packages.

## Idea

A test fixture holds a small C# solution, a library and a test project,
that references at least two NuGet packages, one of them with a transitive dependency, and carries `packages.lock.json`.
A test in the farm's test tier runs a gate tier of that fixture through a farm server started by `internal/testkit/farmkit`
and asserts that:

- the hub side sends exactly the packages the farm's cache lacks, and a second run sends none;
- the farm restores offline from its cache, never from a feed;
- the tier's test results match a local run of the same tier;
- a package missing from the hub's own cache fails the run with a refusal that names the package and a way forward.

The fixture's packages come from a local folder feed committed beside it, so the test needs no network.
