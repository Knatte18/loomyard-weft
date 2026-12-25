# P5 A run in a C# repository goes from start to landing without help

Rendered 2026-12-25 18:23 UTC; every age below is as of then.
Under: [Board](README.md).

[`csharp-runs`](design-csharp-runs.md) · Age 32m · Owner `neve`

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
| T6 | **Run five real C# tasks in cs from start to landing**<br>• Lists what stops or slows a run in a C# repository, each fault with its place in the code | [`csharp-run-trial`](design-csharp-run-trial.md) | darn · driver | starting · Worktree-Create | neve |  | 31m<br>1m | dotnet |
