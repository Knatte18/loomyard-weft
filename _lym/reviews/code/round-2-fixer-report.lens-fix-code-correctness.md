No findings.

- N2 branch, failing input: `runproc.List` fails for one run's owner. `runnerLive` returns `(false, wrapped error)`. The new branch logs a Warn with the run id and error and `continue`s, so that run is not appended and the others are listed.
- The `err` the branch tests is the loop's own variable. `go vet` passed.
- `brokeredRuns` keeps its signature; its only caller is `facts()`.
- No test was added; no stand-in for a failing `runproc.List` exists in `internal/strandbroker`. The gate's tier0 run reported 63 passed, 0 failed.
- The trailer commit is empty and carries two `Loosened-Check` lines.

Calls made: none. Throwaway repositories created: none.
