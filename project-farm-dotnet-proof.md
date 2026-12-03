# P1 Farm proven on C# code with NuGet packages

Rendered 2026-12-03 16:40 UTC; every age below is as of then.
Under: [Board](README.md).

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 3h · Owner `neve`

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

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B3 |  | **dotnet does not start on the farm: Permission denied**<br>• A .NET tier on the farm exits 127 with sh: dotnet: Permission denied | [`farm-dotnet-exec-denied`](design-farm-dotnet-exec-denied.md) |  | 20m<br>20m | farm, dotnet |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | B3<br>B2 |  | 5h<br>20m | farm, dotnet |
