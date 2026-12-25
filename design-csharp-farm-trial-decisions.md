# Decide what follows from the C# farm trial

`csharp-farm-trial-decisions` · Note · feature, farm, dotnet

Depends on: [`csharp-farm-trial`](design-csharp-farm-trial.md)

## The result

The report is `docs/research/csharp-farm-trial.md`.
C# gates work on Septim, also when a run adds or changes NuGet packages, and all four runs landed.

## To decide

- **Where C# gates run.** A tier that takes 2 s on Neve took 14 to 41 s on Septim, after a slot wait of up to 218 s. For a solution this small, `beam.gate_host: auto` looks better than `farm`.
- **What a gate pinned to the farm does when the worktree is not restored:** restore first, refuse, or run on this machine as now (`farm-gate-unrestored-local`).
- **Whether the farm's cache bound fits two hubs.** New runs wait while the caches exceed 8192 MB, until a trim.
- **Whether a verb should report the time spent sending and the packages sent.** Both stand only in the gate's run records, which a run may not read, so the report lacks them.
- **Whether a trial may make a worktree in a sandbox hub.** `lym fabric add` and `lym fabric remove` refuse a task session there, whatever the task's body allows.

The halt on rewritten lock files comes first among the faults (`batch-gate-lock-file-halt`): it stops a run.
