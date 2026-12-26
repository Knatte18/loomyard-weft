# Name swappable parameters in the C# numerics lens and describe CA1502

A swapped pair of `double` arguments compiles and gives a plausible wrong number, and no lens asked a reviewer to look for it.
The C# `numerics` lens now asks for neighbouring parameters of the same primitive type that a caller could swap.
It asks for judgement, so a harmless pair such as `(int x, int y)` is no finding.

`docs/dotnet-hub.md` gets two sections:

- **A complexity limit in the build** says how a repository's owner turns on CA1502, .NET's cyclomatic complexity rule:
  severity `error` in `.editorconfig`, the threshold in `CodeMetricsConfig.txt`,
  and the `AdditionalFiles` item that hands the file to the analyzers.
  The first threshold is the highest value already in the repository.
- **Where the gates run** says when to choose `auto` or `farm` for `beam.gate_host`.

The reports `energy-analyzer-study` and `csharp-farm-trial`, with their index entries, now say what was taken over, turned down and decided.

No Go code changes.

Design decisions:

- The rule's default state, default threshold, file format, `AdditionalFiles` item and the effect of severity `error`
  were checked against Microsoft's documentation.
  That a warning leads to no fix follows from the gate, which passes when the build does.
- The section on `beam.gate_host` also says that the Finalize gate goes to the farm under `auto`,
  since a reader would otherwise expect a small solution's landing gate on the caller's machine.

Not tried: CA1502 in a real C# repository, and what it adds to the build's time.

## Merge danger

**Door:** two-way
**Blast radius:** lenses
