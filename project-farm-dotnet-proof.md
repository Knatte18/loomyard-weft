# P1 Farm proven on C# code with NuGet packages

Rendered 2026-12-04 07:19 UTC; every age below is as of then.
Under: [Board](README.md).

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 17h · Owner `neve`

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
| T8 | **Farm installs the system libraries .NET loads** | [`farm-dotnet-system-libs`](design-farm-dotnet-system-libs.md) | darn · solid | landing · Finalize | neve | `B [2]` | 56m<br>56m | farm, dotnet, gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A test farm in root mode through a user namespace** | [`farm-rootmode-userns-test`](design-farm-rootmode-userns-test.md) | darn · solid |  | 2 |  | 11h<br>11h | farm, testkit, pattern, dotnet |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | darn · solid | T8 |  |  | 20h<br>56m | farm, dotnet |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A shared_build tier runs on the farm** | [`farm-shared-build-tier`](design-farm-shared-build-tier.md) | darn · solid | T7 |  |  | 13h<br>12h | gate, farm |

## Done (2)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Time a .NET tier on the farm against a local run** | [`farm-dotnet-timing`](design-farm-dotnet-timing.md) |  | 13h<br>12h | farm, dotnet |
| T6 | **A test runs a .NET tier through a root-mode farm server** | [`farm-rootmode-dotnet-test`](design-farm-rootmode-dotnet-test.md) |  | 13h<br>12h | farm, dotnet, testkit |
