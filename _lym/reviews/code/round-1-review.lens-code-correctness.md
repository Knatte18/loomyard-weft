```yaml
lens: code-correctness
outcome: reported
```

Task: run the changed configuration, snippets and documented behaviour step by step, for correctness only.

The diff changes no Go function, so the list covers the lens YAML, the doc's snippets and each documented branch.

**Cases run**

| item | case | result |
| --- | --- | --- |
| `csharp.yaml` `numerics` | The added text, with `(int x, int y)`, a colon and commas, inside a `\|` block scalar | correct; it stays one string and the fans are untouched |
| `.editorconfig` snippet | Rule off by default, `AnalysisMode` `All` | correct; Microsoft says to enable it individually with this entry |
| `CodeMetricsConfig.txt` snippet | Complexity 40 and 41 at threshold 40; no file | correct; it fires only above 40, and the default is 25 |
| `Directory.Build.props` snippet | Solution and props file both at the repository root | correct; matches Microsoft's example |
| `Directory.Build.props` snippet | Solution in a subdirectory with its own `Directory.Build.props` | incorrect, finding 2 |
| Severity `error` | One method over the threshold | correct |
| Severity `warning` | Default build, then a build with warnings as errors | correct for the first, incorrect for the second, finding 3 |
| `EnableNETAnalyzers` | SDK-style project targeting an older .NET | correct |
| `gate_host: auto` | Run allowed on the farm, peer connected | correct |
| `gate_host: farm` | Barred run (`results: trx`, or several projects) | correct; it runs on the caller's machine |
| `gate_host: farm` | No peer, a failed restore, or a missing package | incorrect, finding 1 |
| Finalize under `auto` | Run allowed on the farm | correct |
| Finalize under `auto` | Barred run, or no peer | incomplete, finding 4 |
| `lym config beam --set gate_host=farm` | Run from the prime worktree | correct; the value is valid and the same form stands in `docs/hub-view.md:266` |

**Findings**

1. **MEDIUM, `design`, `docs/dotnet-hub.md:274`:** "A run that cannot go to the farm still runs on the caller's machine" is false for several cases under `farm`.
   - Only a run barred by its own shape, or one over the frame cap, falls back.
   - With no peer connected or expected, the call fails.
   - With a failed restore or a package the machine lacks, the call is refused.
   - An owner who picks `farm` on this sentence expects a fallback that does not exist.
   - Evidence: `internal/gatecli/farmdoc.go:77-125` ("fails when none is connected or expected", "is refused"), `placeUnsendable` and `failPlacement` in `internal/gatecli/farmchoice.go`, and `docs/research/csharp-farm-trial.md:60` (call 4, "nowhere, refused").

2. **LOW, `design`, `docs/dotnet-hub.md:213-225`:** The threshold can be silently ignored when the solution is not at the repository's root.
   - The doc puts `CodeMetricsConfig.txt` at the root and the item in the `Directory.Build.props` beside it.
   - MSBuild imports only the nearest `Directory.Build.props` above a project, so one in a subdirectory hides the root's.
   - The severity still applies, so the build then fails at the default of 25.
   - Evidence: the C# sandbox hub has this layout, with `dotnet/LymCsharp.sln` beside `dotnet/Directory.Build.props`. The import rule is from my knowledge of MSBuild; I did not run it.

3. **LOW, `design`, `docs/dotnet-hub.md:238` as numbered in the diff's section, the "Severity" bullet (file line 228):** "With `warning` the build and the gate pass" is false for a repository that treats warnings as errors.
   - Evidence: Microsoft's code analysis `overview.md:185`: "If you use the `-warnaserror` flag when you build your projects, all code analysis warnings are also treated as errors."

4. **LOW, `design`, `docs/dotnet-hub.md:277`:** "only `local` keeps it on the caller's machine" is too absolute, and the cost of the farm route is missing.
   - A barred Finalize run, such as a tier with `results: trx`, runs on the caller's machine under every value.
   - A Finalize run that may go to the farm fails under `auto` when no peer can take it.
   - Evidence: `farmBar` in `internal/gatecli/farmroute.go`, `finalizeOnFarm` and `failPlacement` in `internal/gatecli/farmchoice.go`, and `docs/dotnet-hub.md:58`.

Tool calls: none. No throwaway repository was created.
