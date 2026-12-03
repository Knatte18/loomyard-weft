# P1 Farm proven on C# code with NuGet packages

Rendered 2026-12-03 18:42 UTC; every age below is as of then.
Under: [Board](README.md).

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 5h · Owner `neve`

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
| T5 | **dotnet does not start on the farm: Permission denied**<br>• A .NET tier on the farm exits 127 with sh: dotnet: Permission denied | [`farm-dotnet-exec-denied`](design-farm-dotnet-exec-denied.md) | darn | landing · Finalize | neve | `A [1]` | 2h<br>47m | farm, dotnet |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Time a .NET tier on the farm against a local run** | [`farm-dotnet-timing`](design-farm-dotnet-timing.md) | darn · docs | T5 |  |  | 41m<br>19m | farm, dotnet |
| T6 | **A test runs a .NET tier through a root-mode farm server** | [`farm-rootmode-dotnet-test`](design-farm-rootmode-dotnet-test.md) | darn · light | T5 |  |  | 30m<br>19m | farm, dotnet, testkit |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | darn · solid | T1 |  |  | 7h<br>19m | farm, dotnet |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A shared_build tier runs on the farm** | [`farm-shared-build-tier`](design-farm-shared-build-tier.md) | darn · solid | T1<br>T7<br>T8 |  |  | 27m<br>18m | gate, farm |
