```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I found what calls, reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Change 1: `-maxcpucount:1` added to the fixture build call** (`cmd/lym/csharpfixtures_integration_test.go:77`)
- **Callers and tests:** only `TestCSharpFixtures_CompileWithDotnet` runs the build. No test reads its arguments, so no assertion goes stale. Covered.
- **Docs, unaffected:**
  - `docs/dotnet-hub.md:218` describes the MSBuild settings lym sets in gate runs and agent panes (`MSBUILDDISABLENODEREUSE=1`, `DOTNET_CLI_USE_MSBUILD_SERVER=0`), not a test helper's arguments.
  - `docs/tenter-network.md:26` lists the variables that pass into a tent. The new flag is a command-line argument, not a variable.
- **Research reports quoting the test's time:**
  - `docs/research/speed/tier1-test-revision-2026-11-06/report.md:241`
  - `docs/research/speed/test-time-measure-2026-11-27/report.md:185`
  - `docs/research/speed/test-time-remeasure-2026-12-06/report.md:269`

  These are dated measurement reports, each tied to a commit by its preamble under `PATTERN-research-preamble`. They record one run in the past and do not claim to stay true, so they are not "a quoted figure whose measured case changed". Not a finding.
- **Other dotnet helper:** `internal/gatecli/dotnetfixture_integration_test.go:255` `runDotnetProbe` is a separate helper in another package. It is outside what this change forces.

**Change 2: `DOTNET_gcServer=0` added to `runDotnet`'s environment** (`cmd/lym/csharpfixtures_integration_test.go:149`)
- **Callers:** `dotnetTargetFramework` (`:124`, `dotnet --version`) and the build call (`:77`). Both now run with the variable, which matches the new doc comment's claim of "every .NET process". `dotnet --version` still prints the same output under workstation GC, so `dotnetTargetFramework` still parses it. Covered.
- **Docs and tests:** no doc, stencil, fixture or test names `gcServer`. `docs/research/dotnet-clr-crash-cause.md:139` lists the variables the tests add as of that study, a dated research report. Not a finding.

**Change 3: new doc comment lines on `runDotnet`** (`:138-139`) and the inline comment (`:76`)
- **Placement:** both sit on their own line above the code, with no end-of-line comments. They follow the surrounding style. Whether their claims are true belongs to the correctness lens and the handler, not this one.

**Rubric checks this lens applies**
- **Repository rules:**
  - `PATTERN-child-processes`: the dotnet process is still logged through `internal/logger` before and after it runs (`:151`, `:153`), and the test waits on it through `CombinedOutput`. Covered.
  - `PATTERN-test-speed`, `PATTERN-test-isolation`: the diff changes no tier and adds no test.
  - `PATTERN-config-key-names`: no config key is named.
- **Declared PATTERN changes landed:** the directive declares none. Nothing to check.
- **Commit messages and departures:** commit `cf9a7794` carries a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailer. No assertion was loosened, so neither trailer is needed. Whether the root cause holds is for the handler and the correctness lens.
- **Stencil wording:** the diff changes no stencil. Not applicable.

**Findings:** none.

**Tool calls:**
1. grep across the worktree's Go, Markdown, YAML and template files for `runDotnet`, `maxcpucount`, `gcServer`, `CompileWithDotnet` and "C# fixture compile", plus a grep of `PATTERN.md`, `pattern/` and `docs/` for `DOTNET_` and `maxcpucount`. My context held only the changed file, not its readers outside it.
2. grep of the matched `gatecli` files and research reports, plus `docs/dotnet-hub.md` lines 210–225. This showed how each hit from call 1 references the change, which call 1 listed only by file.

I created no throwaway repositories.
