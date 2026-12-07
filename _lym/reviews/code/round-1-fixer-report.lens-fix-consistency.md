```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings (fix-consistency).

**LOW: sibling descriptions don't mention the new 16-report bound**
- **Changed text:** `maxCrashReports` and the doc comment of `copyCrashReportsToOutput` in `internal/farmserve/runner.go`. The fix also reworded `internal/farmserve/doc.go` and the change description to say the copied and named reports are bounded.
- **Summary:** the wire-side twins still say `CrashReports` names, and the output holds, the run's crash reports with no limit. Past 16 matches that is false.
- **Evidence:**
  - `internal/farmwire/runmessages.go:184`: "CrashReports names the crash reports a crashed runtime of the run wrote, which the run's output holds."
  - `internal/farmwire/doc.go:79`: "A RunResult names the crash reports a crashed runtime of the run wrote; the run's output carries their text."
  - `internal/gatecli/doc.go:82`: "A farm run copies the crash reports a crashed runtime wrote into its output, and a stderr line names them."

I found no other disagreement. The review's `protocol 10` sites are all updated, and the parent's search showed no further literal in `.go` or `.md` files. I made no further tool calls and created no throwaway repository.
