# Run C# gates on the farm, with NuGet packages a run adds

`csharp-farm-trial` · Task · research, dotnet, farm · starting · Worktree-Create

## Operator decision (2026-12-25)

C# is to be tested on the farm, preferably with NuGet packages.

## Question

Do the gates of real C# runs work on the farm, also when a run adds or changes NuGet packages?

## What is known

- `docs/research/farm-csharp-offline-proof.md`: one hand-made tier2 call passed on the farm on 2026-12-04, with the packages of NUnit alone.
- `docs/research/csharp-run-trial.md`: five runs in the sandbox hub `cs` landed, with every gate on Neve.
  Its two faults are the tasks `report-subdirectory-anchor` and `dotnet-gate-several-projects`; do not report them again.
- The projects of `cs` reference only `NUnit`, `NUnit3TestAdapter` and `Microsoft.NET.Test.Sdk`.
- Never tried on the farm: tier0 and tier1 of `cs`, which use a shared build, and any package a run itself adds.
- The orch has set `gate.farm.peers` to `[septim]` in `cs`. No gate call has run there since.

## The trial

The writer runs everything from its pane, against the hub `/home/knatte/Code/lym-csharp-LYMHUB`, which is a sandbox of this hub:
it may write that hub's config and board, release tasks there and make a throwaway worktree there with `lym fabric add`.
For this trial it may start `lym` and `dotnet` there from its shell.
Every other rule and shell guard holds.

Part 1, direct gate calls with `--host farm`, at most six in all:

1. tier0 and tier1 over the whole solution, with nothing changed. The first call may start the farm listener; let the farm connect.
2. In the throwaway worktree: one call with a test that fails, and one with a compile error.
   Judge whether the report shows the cause as a call on Neve would.
3. In the throwaway worktree: one call where a project references a package this machine's package folder lacks.
   Use a package folder of the trial's own through `NUGET_PACKAGES`; never remove anything from the shared `~/.nuget/packages`.
   Judge whether the refusal names the package and a way forward that works.

Part 2, four tasks in `cs`, one run each, with recipe `darn` and the default profile and models.
Release them together.
Set `beam.gate_host` to `farm` in `cs` first, so that no gate falls back to Neve unseen, and unset it afterwards.

- A: use an ordinary package with dependencies of its own, such as `MathNet.Numerics`, in one library project, with tests.
- B: use a package with a native Linux library, such as `Microsoft.Data.Sqlite`, with a test that calls into it.
- C: use a package that generates code at build time, such as `Riok.Mapperly`, with a test of the generated code.
- D: move every version into `Directory.Packages.props`, turn on `packages.lock.json`, and raise one test package to a newer version.

Pick packages this machine's package folder lacks, so that both the restore here and the sending to the farm are tried.
A, B and C may meet D at landing; how that conflict is handled is part of the result.

## Limits

- No repeats, bar one repeat of a call or a run that stopped on something outside the trial, such as the farm being turned off.
- Do not wait for a quiet machine. State the load and the other runs going during each call.
- Never turn the farm on or off, change its settings, or log in to Septim.
  With no farm connected, ask the parent.
- Fix nothing in lym. When a run in `cs` stops on a fault, note the stop text and what it took to get on.

## Report

`docs/research/csharp-farm-trial.md`, with:

- for each gate call: where it ran, tests found and passed, wall time, time spent sending, and the packages sent;
- for each run: landed or not, each stop and what was done about it;
- which kinds of package work on the farm and which do not;
- the faults that need a fix, worst first, each with its place in the code.

File each fault as a note of type `bug` in the project `csharp-runs`.
