# P1 Farm proven on C# code with NuGet packages

Rendered 2026-12-04 09:29 UTC; every age below is as of then.
Under: [Board](README.md).

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 20h · Owner `neve`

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

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate shells set only the soft core-file limit**<br>• ulimit -c 0 sets the hard limit too, which namespace-root farm servers cannot raise | [`gate-core-limit-soft`](design-gate-core-limit-soft.md) | darn | Darn-Write | neve | `A [1]` | 1h<br>1h | gate, farm |
| T9 | **A shared_build tier runs on the farm** | [`farm-shared-build-tier`](design-farm-shared-build-tier.md) | darn · solid | halted · Code-Bouncer | neve | `B [2]` | 15h<br>15h | gate, farm |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The farm runs the Go tests that need dotnet on PATH** | [`farm-dotnet-on-path`](design-farm-dotnet-on-path.md) | darn |  | 1 |  | 31m<br>31m | farm, dotnet |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The farm builds a shared_build hub once per gate call** | [`farm-build-once-per-call`](design-farm-build-once-per-call.md) | darn | T9 |  |  | 3m<br>3m | gate, farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **A tier2 farm run on lym-csharp restores offline and passes** | [`farm-csharp-offline-proof`](design-farm-csharp-offline-proof.md) |  | 6m<br>6m | farm, dotnet |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Farm sends every package the test projects restore** | [`farm-nuget-test-restore`](design-farm-nuget-test-restore.md) |  | 50m<br>50m | farm, dotnet |
