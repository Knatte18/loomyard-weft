# Decide which ideas from the energy-state-analyzer study to take over

`energy-analyzer-study-decisions` · Note · feature, dotnet, lint

Depends on: [`energy-analyzer-study`](design-energy-analyzer-study.md)

The report is `docs/research/energy-analyzer-study.md`.
It finds six ideas worth taking over, the best first; each asks for a yes or a no:

1. Lines in scribe's `code-quality` and the C# `numerics` lens on parameters a caller can swap, and on boolean flags.
2. Lines in scribe's `code-quality` on treating a finding: keep the better code, never loosen a rule to pass, keep a long `switch`.
3. .NET's own complexity rule, CA1502, as a build error in a C# repository, and a section on it in `docs/dotnet-hub.md`.
4. A report of functions a change makes too long, measured against the merge base. The report advises to wait until C# runs show the need.
5. Refactoring tasks for the files that change most often and are longest, such as `internal/loomcli/wiring.go` and `internal/battencli/wire.go`.
6. One trial by hand of the tool's `--duplicates` on a C# repository, which downloads and runs an outside program.

The report advises against using the tool itself in lym's gates.
The user note `energy-analyzer-followup` covers the same walk through the findings with the operator; one of the two can be closed.
