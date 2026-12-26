# Decide what follows from the C# farm trial

`csharp-farm-trial-decisions` · Note · feature, farm, dotnet · done

## The result

The report is `docs/research/csharp-farm-trial.md`.
C# gates work on Septim, also when a run adds or changes NuGet packages, and all four runs landed.

## Built since the trial

- A landing batch's gate discards what it changes in tracked files, such as a rewritten `packages.lock.json` (`54a7eba4d`).
  A run that gates alone still stops when its gate rewrites a tracked file.
- The four other faults of the report are fixed (`81f3798b9`).
  A gate that may go to the farm restores an unrestored project first; when that fails, a call that never falls back to the calling machine is refused,
  and any other runs on that machine and prints the cause.

## To decide

- **Where C# gates run.** A tier that takes 2 s on Neve took 14 to 41 s on Septim, after a slot wait of up to 218 s. For a solution this small, `beam.gate_host: auto` looks better than `farm`.
  These times are from before the farm's restore stopped running the NuGet audit, about 6 s for each project with packages; they are not measured again.
- **Whether the farm's cache bound fits two hubs.** New runs wait while the caches exceed 8192 MB, until a trim.
- **Whether a verb should report the time spent sending and the packages sent.** Both stand only in the gate's run records, which a run may not read, so the report lacks them.
- **Whether a trial may make a worktree in a sandbox hub.** `lym fabric add` and `lym fabric remove` refuse a task session there, whatever the task's body allows.
