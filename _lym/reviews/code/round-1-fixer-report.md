---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed \"fails when no farm is connected or expected\" is narrower than the code: a connected farm that refuses also fails the run (decideRoute in internal/gatecli/farmchoice.go), so the text says \"when no farm can take it\". A sentence was added because a hub with no linked peer that runs its tiers keeps every run local (BarNoPeer in lymnet/farmcore/placement.go)."
  - id: F2
    disposition: fixed-differently
    reason: "Made as proposed, except the last sentence: it now says that the runs staying local under farm stay under every value, so it also covers the no-peer case."
  - id: F3
    disposition: fixed-differently
    reason: "Made as proposed, plus two limits: a repository whose projects use different Directory.Build.props files needs the threshold file beside each, and a nearer file that imports the root one does read it."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed `dotnet build --no-incremental` drops the properties gate.build passes and fails early under warnings as errors, so the text runs the gate.build command with --no-incremental added and names -p:TreatWarningsAsErrors=false. The older-targets bullet moved above, since the measurement needs the analyzers on."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## What changed

- `docs/dotnet-hub.md`, section `A complexity limit in the build`: where `CodeMetricsConfig.txt` goes and why (F3), how to find the first threshold (F4), and the warnings-as-errors limit on `warning` (F5).
- `docs/dotnet-hub.md`, section `Where the gates run`: what stays on the caller's machine under `farm`, when a run fails or is refused (F1), and the Finalize gate under each value (F2).
- `docs/research/energy-analyzer-study.md`, `docs/research/csharp-farm-trial.md` and both their entries in `docs/research/README.md`: the slug (F6).

The CA1502 message named by F4 was read in `Microsoft.CodeAnalysis.NetAnalyzers.dll` of SDK 10.0.116: it names the method and its complexity.
The measuring step was not run against a real solution.

`lym gate test --guards` passed before the first commits and again before the self-check commit.
No test was added or changed.
Commits: `40d14f77f`, `9d74285ac`, `20de4a773`.

## Self-check

- fix-code-correctness, LOW, "no farm can take it" is false for a hub with no linked peer that runs its tiers: fixed as proposed (premise checked against `RunBar`).
- fix-code-correctness, LOW, the measuring build drops the properties `gate.build` passes: fixed as proposed.
- fix-code-correctness, LOW, a nearer `Directory.Build.props` may import the root one: fixed as proposed.
- fix-code-consistency: no findings, and no set left unchecked.
- fix-proposal, LOW, a repository may use several `Directory.Build.props` files: fixed as proposed.
- fix-proposal, LOW, the measurement misses older targets before `EnableNETAnalyzers` is set: fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
