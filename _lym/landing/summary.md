# Ask the C# numerics lens for swappable parameters; document CA1502

Changes for C# repositories, taken from `docs/research/energy-analyzer-study.md` and
`docs/research/csharp-farm-trial.md`.
No Go code changes.

- The `numerics` lens in `internal/lenses/sets/csharp.yaml` now also looks for neighbouring parameters of the same
  primitive type that a caller could swap, such as two `double` values of different meaning or unit,
  where the swap compiles and gives a plausible wrong number.
  It asks for judgement, so a harmless pair such as `(int x, int y)` is no finding.
- `docs/dotnet-hub.md` says how a repository turns on CA1502, .NET's cyclomatic complexity rule:
  the severity in `.editorconfig`, the threshold in `CodeMetricsConfig.txt`, and how to find the first threshold,
  which is the highest complexity already in the code.
  Turning it on stays the choice of each repository's owner.
- `docs/dotnet-hub.md` also says how to choose `beam.gate_host`:
  `auto` for a small solution and `farm` for a large one.

The two research reports and their entries in `docs/research/README.md` record what was decided.
Of the study's six ideas, the first three are taken over;
the skill lines of ideas 1 and 2 are for the scribe repository and are not in this change.
Ideas 4, 5 and 6 are turned down for now:
the figures do not justify the length check, and nobody needs the ranking or the duplicate search yet.
From the farm trial, the farm's cache bound stays until two hubs meet it, and no verb reports the sending time for now.
A trial that needs a worktree in a sandbox hub has the orch make it.

To check by hand:

- The CA1502 steps in `docs/dotnet-hub.md` were not run against a real solution,
  including reading the highest complexity from the warnings.
- In `## Where the gates run` of `docs/dotnet-hub.md`, check that `farm` does not promise a fallback to the caller's
  machine for runs that fail or are refused when no farm can take them or packages cannot be restored.
- In the same section, check that the sentence on the Finalize gate is not too absolute:
  some runs stay on the caller's machine under every `beam.gate_host` value.
- In `## A complexity limit in the build`, check the placement of `CodeMetricsConfig.txt`:
  a project with a nearer `Directory.Build.props` does not read the root's threshold file
  unless the nearer props file imports the root's `Directory.Build.props`.

## Merge danger

**Door:** two-way
**Blast radius:** lenses
