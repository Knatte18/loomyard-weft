No findings.

The sites that write a log tail from a verify log are all covered or deliberately left:
- **Webster:** `LogTail` at `internal/websterengine/verifygate.go:500`, `:509` and `:657` all take their output from `readOutput`, which now strips budget lines.
- **Weaver plan-level verify:** `internal/weaverengine/verify.go:217` passes the stripped output to `failureReport`.
- **Weaver batch gate:** `internal/weaverengine/strand.go:158` still passes raw output. The review chose that, since the batch's own agent gets the finding like any failure.
- **Drift:** `readLogTail` at `internal/driftengine/steprun.go:182` reads a drift step log, not a verify log.

I did not check F2–F5, whose premises are single sites.

Tool calls (1):
- `grep` for `LogTail(` and `failureReport(` across non-test Go files, because my context did not list every call site.

No throwaway repositories created.
