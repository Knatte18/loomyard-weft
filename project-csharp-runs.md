# P5 A run in a C# repository goes from start to landing without help

Rendered 2026-12-25 20:22 UTC; every age below is as of then.
Under: [Board](README.md).

[`csharp-runs`](design-csharp-runs.md) · Age 2h · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

## Aim

C# is the operator's most important language: a run in a C# repository goes from start to landing without help, as a run in a Go repository does.

## Plan

`csharp-run-trial` runs real tasks in the sandbox hub `cs` and lists what failed.
Each fault it finds that needs a fix becomes a task of this project.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Run C# gates on the farm, with NuGet packages a run adds**<br>• Real C# runs in cs with every gate on Septim, adding ordinary, native and code-generating packages | [`csharp-farm-trial`](design-csharp-farm-trial.md) | darn · research | landing · Finalize | neve | `A [1]` | 27m<br>27m | dotnet, farm |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **A gate call naming several .NET test projects runs them all, and a failed tier shows its error line**<br>• dotnet test takes one project, so a gate call naming two fails, and the failure report hides the MSBuild error | [`dotnet-gate-several-projects`](design-dotnet-gate-several-projects.md) | darn · light | T10 |  |  | 54m<br>54m | dotnet, gate |

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **A landing gate that rewrites packages.lock.json halts the run**<br>• The batch gate's restore changes tracked lock files, so the worktree cannot go back on its branch | [`batch-gate-lock-file-halt`](design-batch-gate-lock-file-halt.md) | darn · light |  |  |  | 1m<br>0m | landing, dotnet |
| T2 | `draft` **Each NuGet restore on the farm spends about 6 s on an audit it cannot make**<br>• The vulnerability audit asks nuget.org, which a farm run cannot reach, and leaves NU1900 warnings | [`farm-nuget-audit-offline`](design-farm-nuget-audit-offline.md) | darn · light |  |  |  | 1m<br>0m | farm, dotnet |
| T4 | `draft` **Fix .NET gate faults: farm pin lost unrestored, local workload check, one farm build error**<br>• --host farm and beam.gate_host farm fall back to this machine, exit 0, for want of a dotnet restore | [`farm-gate-unrestored-local`](design-farm-gate-unrestored-local.md) | darn · solid |  |  |  | 1m<br>0m | gate, farm, dotnet, process |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F5 |  | **Decide what follows from the C# farm trial**<br>• C# gates work on the farm with new packages; which hosts C# runs should use, and which faults come first | [`csharp-farm-trial-decisions`](design-csharp-farm-trial-decisions.md) | T7 |  | 1m<br>1m | farm, dotnet |
