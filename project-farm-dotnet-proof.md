# P1 Farm proven on C# code with NuGet packages

Rendered 2026-12-04 08:48 UTC; every age below is as of then.
Under: [Board](README.md).

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 19h · Owner `neve`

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
| T2 | **Farm sends every package the test projects restore** | [`farm-nuget-test-restore`](design-farm-nuget-test-restore.md) | darn | starting · Worktree-Create | neve |  | 9m<br>9m | farm, dotnet |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The gate reads NU1301 as a restore failure, not a shortage** | [`nu1301-not-shortage`](design-nu1301-not-shortage.md) | darn |  | 2 |  | 9m<br>9m | gate, dotnet |
| T9 | **A shared_build tier runs on the farm** | [`farm-shared-build-tier`](design-farm-shared-build-tier.md) | darn · solid |  | 1 |  | 14h<br>14h | gate, farm |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate shells set only the soft core-file limit**<br>• ulimit -c 0 sets the hard limit too, which namespace-root farm servers cannot raise | [`gate-core-limit-soft`](design-gate-core-limit-soft.md) | darn | T12 |  |  | 1h<br>1h | gate, farm |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T7 | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) |  | 21h<br>2h | farm, dotnet |
