# P5 A run in a C# repository goes from start to landing without help

Rendered 2026-12-25 19:54 UTC; every age below is as of then.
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
| T1 | **Reports read the runs of a hub anchored in a subdirectory**<br>• Cost, timing and landed-runs reports read no run of a hub whose anchor is below its repository root | [`report-subdirectory-anchor`](design-report-subdirectory-anchor.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 27m<br>27m | report, shed |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **A gate call naming several .NET test projects runs them all, and a failed tier shows its error line**<br>• dotnet test takes one project, so a gate call naming two fails, and the failure report hides the MSBuild error | [`dotnet-gate-several-projects`](design-dotnet-gate-several-projects.md) | darn · light | T10 |  |  | 27m<br>27m | dotnet, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Run C# gates on the farm, with NuGet packages a run adds**<br>• Real C# runs in cs with every gate on Septim, adding ordinary, native and code-generating packages | [`csharp-farm-trial`](design-csharp-farm-trial.md) | darn · research |  |  |  | 0m<br>0m | dotnet, farm |
