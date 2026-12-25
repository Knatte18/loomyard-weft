# Decide what to fix after the five C# runs

`csharp-run-trial-decisions` · Note · feature, dotnet, report, gate

Depends on: [`csharp-run-trial`](design-csharp-run-trial.md)

Report: `docs/research/csharp-run-trial.md`.

Decisions asked for:

- Fix the cost, timing and landed-runs reports, which read no run of a hub anchored in a subdirectory (fault 1).
- Fix a gate call naming two .NET test projects, which fails with no error line (fault 2).
- Whether to set `gate.farm.peers` on the sandbox hub `cs`, whose gates all ran locally; that this is the cause was not tested.