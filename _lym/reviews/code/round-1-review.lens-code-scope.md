```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the goal points of the decision record.

**Decisions** (the record stands alone, with no `Added after Discussion` entries)
- **G1:** a call naming several .NET test projects runs each of them, the way the computed scopes do, and reports one result.
- **G2:** a tier run that fails before any test runs shows its log's error line, on this machine as on the farm, whatever the language.
- **G3:** set `status` and `outcome` of `docs/research/csharp-run-trial.md` to what then holds.

**Changes and what they trace to**

| Change | Traces to |
| --- | --- |
| `oneTargetPerInvocation` in `scopekind.go`; `slices.Chunk` in `scopeInvocations` (`tiers.go`) | G1 |
| `cfg` parameter passed in `nestedmodules.go` and `planTierRuns` | forced by the G1 change |
| New `TestPlanTierRuns` row | forced by G1 |
| `docs/dotnet-hub.md` line; `doc.go` line on explicit targets | forced by G1 |
| `failed.host != ""` dropped in `tierFailedRun`, with its comments and the `doc.go` failure-report lines | G2 |
| `TestTierFailedRun` row changed from `ALocalRunListsNone` to `ALocalRunListsTheLastErrorLine` | forced by G2, since the old expectation is the behaviour G2 reverses |
| `vstestCounter.invocationError` and `Unparsed`, the `counter` interface comment, the new `TestCounters` row | G2 together with G1. The goal names `vstestCounter.Unparsed` returning nil as a cause. With one run over several projects, the `Discovered == 0` fallback alone would miss a project that fails to build after another ran its tests. |
| Preamble of `csharp-run-trial.md` | G3 |
| Index entry in `docs/research/README.md` | forced by G3 through `PATTERN-research-preamble` |

No change is untraced.

**Decisions and what builds them**
- **G1:** built. The run stops at its first failing invocation, so later projects stay unrun. That is not a gap, because `runInvocations` does the same for computed scopes and the goal says "the way the computed scopes do".
- **G2:** built for .NET, and for logs whose error reads `error:` or `error <code>:`. It is only partly built for "whatever the language" (finding 1).
- **G3:** built. `status` was already `acted-on`, and `outcome` now covers fault 2.

`all_targets` naming two projects in one whole run (`docs/dotnet-hub.md`, the tier0 example) is outside G1, which covers a call that names the projects. I raise no finding on it.

**Findings**

1. **LOW, class `scope`**, `internal/gatecli/failurereport.go:72` (`errorWord`), reached from `tierFailedRun` at line 117.
   - **Summary:** G2 asks for the error line "whatever the language", but the newly widened fallback still uses a pattern that misses common Python and JavaScript error lines.
   - **Evidence:** `errorWord` is `(?i)\bfatal error\b|\berror(\s+[A-Z]+[0-9]+)?\s*:`. The `\b` before `error` rejects `ModuleNotFoundError: No module named 'x'`, `ImportError: …`, `SyntaxError: …` and `TypeError: …`.
   - **Effect:** `junitCounter.Unparsed` returns nil (`internal/gatecli/junitcounter.go:163`). A local pytest or vitest run that fails before any test on such a line therefore gets no error line, unless another line in the log matches.
   - **Why only LOW:** such a run still lists the exit-code cause from `junitCounter.RunMessages`, so the report is not empty. This comes from reading the pattern; I did not run it.
   - **Fix:** let `errorWord` also match an exception name ending in `Error:`, and add a row to `TestTierFailedRun`.

**Tool calls:** none. No throwaway repository was created.
