# P1 Farm proven on C# code with NuGet packages

Rendered 2026-12-03 14:37 UTC; every age below is as of then.
Under: [Board](README.md).

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 1h · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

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

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Farm test over a C# fixture with NuGet packages**<br>• A C# fixture with NuGet references runs a gate tier through a test farm, checked against a local run | [`farm-dotnet-nuget-fixture`](design-farm-dotnet-nuget-fixture.md) | darn | halted · Code-Bouncer | neve | `A [1]` | 1h<br>1h | farm, dotnet, testkit |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Trial: lym-csharp gate tier on the farm against a local run**<br>• A real .NET hub runs a gate tier on Septim farm, measured against local | [`farm-dotnet-live-trial`](design-farm-dotnet-live-trial.md) |  | 1h<br>29m | farm, dotnet |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | R1 |  | 3h<br>29m | farm, dotnet |
