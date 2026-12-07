```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the decision it builds and each decision to the changes that build it.

**Decisions (the answer key is the decision record alone)**
- G1, Goal "What was seen": a .NET farm run of the gatecli C# fixture ends with `Internal CLR error. (0x80131506)` and exit 134, and the gate reruns the tier on this machine. This is a report, not a request for a change. The added entry narrows what it asks for to D1.
- G2, Goal "How it was reached": how the crash was reproduced. It asks for no change, and D1 rules out repro calls.
- G3, Goal "Open": the cause is unknown. D1 leaves it open on purpose and scopes the task to diagnostics.
- D1, the added entry "No test seam": a .NET farm run that ends on exit 134 keeps the runtime's crash output and names it in its result, so the next crash shows its cause. No repro calls.

**Changes and what each traces to**
- C1, the .NET runtime's crash-report settings and the `dotnetCrashDumpPrefix` constant (`internal/farmserve/dotnet.go`): traces to D1. This is what makes a crashed runtime leave output worth keeping.
- C2, the `serverToolchain` seam gains `crashReportPattern`, and `settings` now takes the run's temp directory (`language.go`, `golang.go`, `python.go`): forced by C1 and C3. The runner needs each toolchain kind's glob, and the dump name needs the temp directory. Go and Python return empty, which is what the interface change requires.
- C3, the runner copies the reports into the run's output and fills `result.CrashReports` (`runner.go`: `copyCrashReportsToOutput`, `crashReportText`, `maxCrashReportBytes`): traces to D1. It covers both halves: the report is kept in the output and named in the result.
- C4, `RunResult.CrashReports`, `ProtocolVersion` going from 10 to 11, and the pin of the `crash_reports,omitempty` field name (`internal/farmwire/runmessages.go`, `messages.go`, `pairing_test.go`): traces to D1's "names it in its result". The protocol bump and the field-name pin follow from the shape change, per farmwire's doc rule ("A change to their shape bumps ProtocolVersion").
- C5, the caller prints, logs and records among its causes a line naming the reports (`internal/gatecli/farmattempt.go:690-696`): traces to D1's "so the next crash shows its cause". The name in the result would otherwise reach no reader of the gate's log or record. It changes no exit-134 classification, which stays in place for the local rerun.
- C6, package docs (`farmserve/doc.go`, `farmwire/doc.go`, `gatecli/doc.go`): forced by C1, C3, C4 and C5, whose behaviour the docs describe.
- C7, tests (the `TestRunSettings` row assertions, `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime`, and the `TestRunFarmAttemptJudgesOnTheCallersSide` row): forced by C1, C3 and C5.

**Decisions and the changes that build them**
- D1: built by C1, C3, C4 and C5, with C2, C6 and C7 forced by them.
- G1, G2 and G3: D1 narrows them to diagnostics, so no change is owed beyond D1's. Making no repro calls is consistent with D1.

**Findings:** none. Every change traces to D1 or is forced by a change that does, and D1 has changes that build it.

One note for the handler, not a scope finding: the copy runs whenever a run's temp directory holds a matching report, whatever the exit code, not only on exit 134 (`internal/farmserve/runner.go:214-220`). A report exists only if a runtime crashed, so D1's trigger is met in practice and nothing outside its purpose is added.

Tool calls: none. I made no throwaway repositories.
