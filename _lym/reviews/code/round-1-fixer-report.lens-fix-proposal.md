```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposed changes as the fixer carried them out.

**LOW: `docs/dotnet-hub.md`, "A complexity limit in the build", threshold placement (F3)**
- **Problem:** "beside the `Directory.Build.props` the projects already use" assumes there is only one.
- **Case:** a repository has `src/Directory.Build.props` and `tests/Directory.Build.props`, and neither imports a parent. The owner wires `CodeMetricsConfig.txt` beside one. The other projects get severity `error` from the root `.editorconfig` but the default threshold of 25, so they can fail the build.
- **Evidence:** the new sentence itself, "MSBuild imports only the nearest `Directory.Build.props` above a project". The text needs to say each such file.

**LOW: same section, "When no warning comes, any threshold from 10 up passes" (F4)**
- **Problem:** the measuring step comes before, and does not mention, the "Older targets" requirement.
- **Case:** a `netstandard2.0` project has a method of complexity 60, and `EnableNETAnalyzers` is not yet set. The measuring build gives no warning for it, so the owner picks a low threshold. Once the owner follows the "Older targets" bullet, `gate.build` fails on that method.
- **Evidence:** the "Older targets" bullet, "code analysis is on by default only for projects that target .NET 5 or later".

I found no breaking case for F1, F2, F5 or F6. I also checked whether a bare `CA1502: 10` would report type totals and inflate the "highest value". It does not: the analyzer source excerpt shows CA1502 applying to methods only.

Tool calls:
- `ToolSearch`: loaded `WebSearch`, which my context did not have.
- `WebSearch` (standard): how CA1502 treats a threshold with no symbol kind, which the context did not show. It was inconclusive.
- `WebSearch` (extended): the analyzer source for which symbol kinds CA1502 checks, which the context did not show.

No throwaway repositories created.

Sources:
- [CodeMetricsAnalyzer.cs](https://source.dot.net/Microsoft.CodeAnalysis.NetAnalyzers/Microsoft.CodeQuality.Analyzers/Maintainability/CodeMetricsAnalyzer.cs.html)
- [CA1502: Avoid excessive complexity](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1502)
