```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions that ask for it (lens code-scope).

**Decisions** (goal points of the board entry; the record has no `Added after Discussion` entries)

- G1: the `numerics` lens asks for swappable neighbouring parameters, with judgement.
- G2: a short CA1502 section in `docs/dotnet-hub.md`, with each claim checked against Microsoft's documentation.
- G3: the energy-analyzer study's `status` and `outcome` say what was taken over and what was turned down.
- G4: `docs/dotnet-hub.md` says how to choose `beam.gate_host`.
- G5: the farm trial's `status` and `outcome` say what was decided on 2026-12-26.
- G6: no lym code changes.

**Per change**

| change | traces to |
| --- | --- |
| `internal/lenses/sets/csharp.yaml:45-49`, two new sentences; the lines after them only rewrap | G1 |
| `docs/dotnet-hub.md:199-234`, CA1502 off by default, owner's choice, severity, threshold, first threshold, warning | G2 |
| `docs/dotnet-hub.md:219-225`, the `AdditionalFiles` item | G2, forced: Microsoft's CA1502 page requires it for the threshold file to be read |
| `docs/dotnet-hub.md:235-236`, the `EnableNETAnalyzers` note | G2, a precondition of turning the rule on for older targets |
| `docs/dotnet-hub.md:265-274`, `auto` or `farm` by size, with the trial's figures | G4 |
| `docs/dotnet-hub.md:276-277`, the config command and the Finalize note | G4, part of what the choice does |
| `docs/research/energy-analyzer-study.md:7-14` | G3 |
| `docs/research/csharp-farm-trial.md:16-20` | G5 |
| `docs/research/README.md`, two outcome lines | forced by G3 and G5 through `PATTERN-research-preamble` |

No change traces to no decision.

**Per decision**

- G1: built by the lens change. It carries the same-type condition, the two-`double` example, the plausible wrong number and the `(int x, int y)` exception.
- G2: built. All the points the entry names are in the section.
- G3: built. It covers ideas 1 to 3, the mail to scribe, and ideas 4 to 6 with their reasons; `status` went from `open` to `acted-on`.
- G4: built, with both cases and the link to the trial.
- G5: built, with all four decisions. `status` was already `acted-on`, so it needed no edit.
- G6: held. The diff touches three docs/research files, one doc and one lens YAML file, and no Go file.

**Findings:** none.

**Tool calls:** none. **Throwaway repositories:** none.
