```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fixes, rerunning the set searches.

**Unchecked findings:** none of the set-premise findings. F2 and F5 are single sites, so I ran no search for them.

- **F1:** a repository-wide search for a pinned protocol 10, outside `.git`, `_lym`, `.lym` and `.scratch`, found no remaining member.
- **F3 and F6:** every path through `writeCrashReportBody` returns to `crashReportText`, which writes the closing line. No member is missed.

**Findings**

1. **LOW**
   - **Changed text:** the F4 bound (`maxCrashReports` in `internal/farmserve/runner.go`, and the sentence changed in `internal/farmserve/doc.go`).
   - **Summary:** sibling comments still say every crash report is named or copied, but only the first 16 matches now are.
   - **Evidence:**
     - `internal/farmwire/runmessages.go:184`: "CrashReports names the crash reports a crashed runtime of the run wrote, which the run's output holds."
     - `internal/farmwire/doc.go:79`: "A RunResult names the crash reports a crashed runtime of the run wrote; the run's output carries their text."
     - `internal/gatecli/doc.go:82`: "A farm run copies the crash reports a crashed runtime wrote into its output, and a stderr line names them."

**Tool calls**
- A repository-wide grep for pinned protocol 10, because my context held only a narrower search made before the fix.
- A grep for crash report comments and markdown, because my context showed only fragments of the sibling docs and not the whole set after the F4 bound.

I created no throwaway repositories.
