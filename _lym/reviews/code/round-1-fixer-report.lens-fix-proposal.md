```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out (F1–F6).

**LOW: F4's bound leaves two statements of `RunResult.CrashReports` unqualified**
- **Changed text:** `maxCrashReports` in `internal/farmserve/runner.go`.
- **Summary:** the result now names only the first 16 matching reports, but the wire contract still says it names the reports the runtime wrote.
- **Evidence:** `internal/farmwire/runmessages.go:184` says "CrashReports names the crash reports a crashed runtime of the run wrote, which the run's output holds". `internal/farmwire/doc.go:79` says "A RunResult names the crash reports a crashed runtime of the run wrote". The fixer updated `internal/farmserve/doc.go` and the change description for the bound, but not these two.

I built no failing case for the F1, F2, F3, F5 or F6 proposals.

I made no further tool calls and created no throwaway repository.
