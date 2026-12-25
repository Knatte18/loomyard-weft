---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/csharp-run-trial.md:9
    summary: The study's rewritten outcome names no landing commit or slug for what was done, which the preamble definition PATTERN-research-preamble rests on requires for each item.
    fix: "In the preamble's `outcome` of docs/research/csharp-run-trial.md, end the first item with its slug, so it reads \"every report over landed runs now reads the runs of a hub anchored in a subdirectory (`report-subdirectory-anchor`);\", and end the last item with this change's slug, so it reads \"and a tier run that fails before any test runs names its log's last error line (`dotnet-gate-several-projects`).\". Keep the block scalar form and leave the rest of the report as it is. The index entry in docs/research/README.md may stay shorter and needs no slug."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/gatecli/failurereport.go:71
    summary: The error-line fallback now serves local runs of every language, but its pattern matches no exception line such as ModuleNotFoundError, so a pytest run that fails before any test on one still shows no error line.
    fix: "In internal/gatecli/failurereport.go, change `errorWord` to `(?i)\\bfatal error\\b|\\b\\w*error(\\s+[A-Z]+[0-9]+)?\\s*:` so a name ending in `Error` before the colon also matches, and extend its comment to name that form, such as `ModuleNotFoundError:`. `1 Error(s)` still does not match. Add one row to `TestTierFailedRun` in internal/gatecli/failurereport_test.go: a local run with `ExitCode: 4`, nothing discovered, and the log line `E   ModuleNotFoundError: No module named 'module_that_does_not_exist'` (the text internal/gatecli/trx_test.go already holds), wanting that line as `unparsed`. Unverified: a real pytest run was not driven, only the pattern against lines of this shape."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: docs/dotnet-hub.md:20
    summary: The guide says a call naming several test projects runs the tier once per project, but the run stops at the first project that fails and leaves the later ones unrun.
    fix: "In docs/dotnet-hub.md, add this sentence on its own line right after line 20: \"Either way the run stops at the first project that fails, so the projects after it stay unrun until the call is run again.\""
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/failurereport.go#reportLines
    summary: Two comments still call the lines under `its output:` output that no test event carried, wording the diff replaced in the sibling comments because a vstest error line is not defined by test events.
    fix: "In the doc comment of `reportLines` in internal/gatecli/failurereport.go, change \"The output no test event carried follows them.\" to \"The output lines kept outside any test follow them.\". In internal/gateslot/runlog.go, change the comment of `ReportOutputLine` to \"ReportOutputLine, indented under a run, opens the output lines kept outside any test; it names no failure.\"."
---

The change does what the task asks for .NET.
Each named project gets its own invocation, the tier reports one result, and a local run that fails before any test shows its error line.
One rule violation in the study's preamble blocks, and the "whatever the language" part of the task is only partly met.

What I ran:

- `dotnet test A/A.csproj B/B.csproj` on SDK 10.0.116 exits 1 with `MSBUILD : error MSB1008: Only one project can be specified.`, and the gate's pattern matches that line.
- `lym gate test --tier 0 ./internal/gatecli` over `TestCounters`, `TestPlanTierRuns` and `TestTierFailedRun`: 127 passed, 0 failed.
- The current and the proposed `errorWord` through `grep -Pi` over sample lines.

I did not run the gate itself over two real .NET projects.

### [BLOCKING] The study's outcome names no commit or slug

**Location:** `docs/research/csharp-run-trial.md:9`

**Issue:** `docs/research/README.md:28` defines `outcome` as "what was done because of the study, each item with its landing commit or slug", and `PATTERN-research-preamble` says "The index defines each field."
The rewritten outcome has two items and no commit or slug.
The first item lacked one before this change, but the task asks this change to set the outcome and names `report-subdirectory-anchor` as fault 1's task.
The effect is small and no test checks it; it blocks only because every violation of a listed constraint does.

### [MEDIUM] The error line is still missed for exception names

**Location:** `internal/gatecli/failurereport.go:71`

**Issue:** The task asks for the log's error line "whatever the language".
`errorWord` needs a word boundary right before `error`, so `ModuleNotFoundError:`, `ImportError:`, `SyntaxError:` and `TypeError:` do not match.
`junitCounter.Unparsed` returns nil, so the fallback is the only source of such a line for pytest and vitest.
A pytest run whose `conftest.py` fails to import then lists only its exit code's meaning, not the missing module.

### [LOW] The guide leaves out that a failing project stops the run

**Location:** `docs/dotnet-hub.md:20`

**Issue:** `runInvocations` returns at the first non-zero exit, for named projects as for computed scopes.
That matches the task, which asks for "the way the computed scopes do".
The guide's new line says the tier runs once per project, so a reader can take a project after the failing one as tested.

### [NIT] Two comments keep the old wording

**Location:** `internal/gatecli/failurereport.go`, `reportLines`, and `internal/gateslot/runlog.go:509`

**Issue:** The diff reworded `failedRun.unparsed` and `renderFailureReport` to lines "kept outside any test".
These two comments describe the same lines and still say "no test event carried".

## Focus answers

- **Several invocations and `Unparsed`:** correct in every order. The run stops at the first failure, so the failing project is always the last one read, and `startInvocation` clears the earlier project's line. A results file is read before `Unparsed` is called.
- **`tierFailedRun`:** tier, vet and guard runs reach it; a refusal and a failed build do not. A Go run's plain output is already in `Unparsed`, so the fallback mostly serves `vstest` and JUnit runs.
- **`scopeInvocations`:** `-C`, timeouts, counts, results files and logs combine as for computed scopes. A run of several `vstest` invocations stays on this machine.
- **Other paths with several explicit targets:** I found none that skips the split. A whole run over an `all_targets` of several projects is a separate case, listed below.
- **Prose:** F1, F3 and F4.
- **Tests:** the changed rows check what their names say. No row drives a run of several invocations through to the report; the planning, counter and report rows cover its parts.

## Rejected

- A whole run over an `all_targets` that lists two projects, as the example in `docs/dotnet-hub.md` does, still puts both into one `dotnet test` command and should fail with MSB1008. The task covers a call that names the projects, and the diff leaves this path as it was.
- A `vstest` run killed by its timeout can list an `error:` line a test printed (lens code-correctness). The timeout is still listed as the cause, and the line is shown as output, not as a cause.
- The fallback can repeat a cause line the gate wrote to the log (lens code-correctness). It is a duplicate of a true cause, and farm runs already behaved so.
- `dotnet test --no-build` on an unbuilt project prints "The argument … is invalid" with no error word, so the report shows no line for it. The log holds no error line in any general form, and the report still points to the log.
