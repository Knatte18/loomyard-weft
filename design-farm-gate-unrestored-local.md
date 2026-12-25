# A gate pinned to the farm runs locally when a .NET project is not restored

`farm-gate-unrestored-local` · Note · bug, gate, farm, dotnet

## What was seen

In the C# farm trial (`docs/research/csharp-farm-trial.md`, fault 2) a direct call with `--host farm` and the first gate of two of four runs under `beam.gate_host: farm` ran on Neve.
Each had a project with no lock file and no restore result as new as its project file. A fresh worktree is always so, and so is one whose writer built only some projects.
The gate prints the reason and exits 0, while a package missing from this machine's folder refuses the call.

- `worktreePackages` returns the error (`lymnet/farmcaller/dependencies.go`).
- `placeTier` turns it into a local placement without asking whether the call is pinned to the farm (`internal/gatecli/farmchoice.go`).

## Idea

Run `dotnet restore` in the worktree before the placement when a project lacks a current restore result. That also fetches a package this machine lacks. If the restore fails, a pinned call refuses instead of running here.
