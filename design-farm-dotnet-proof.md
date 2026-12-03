# Farm proven on C# code with NuGet packages

`farm-dotnet-proof` · Project · feature, farm, dotnet

## Aim

The farm is proven on C# code that takes NuGet packages, not only on Go:
a .NET hub's gate tiers run on the farm and give the same results as a local run,
with the packages the hub's lock file names sent from the hub's own cache.

## Operator decision (2026-12-03)

The farm must be tested with C# code and with NuGet packages, set up as a project of its own.

## Members

- `farm-dotnet-nuget-fixture`: a C# fixture with NuGet references, run through the farm in a test.
- `farm-dotnet-live-trial`: a real .NET hub runs its gate tiers on the farm, measured against a local run.
- `farm-dotnet-warm-tree`: an incremental .NET build tree on the farm, built only if the trial shows the build dominates.
