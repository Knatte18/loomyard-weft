```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals of F1–F5 as the fixer carried them out, through the fix-proposal lens.

**Finding 1 — MEDIUM — F2, `internal/reedengine/lifecycle.go`, the final `return errors.Join(refused...)` in `Resume`**

Returning the refusals as `Resume`'s error makes a mostly successful resume look like a total failure to both callers.
- Case: strands A (marked, scope fails) and B (unmarked) are both non-live.
  - `Resume` launches B, persists it, and returns a populated `ResumeResult` plus the joined error.
- `internal/reedcli/resume.go:38-42` handles any non-nil error with `output.Err(...)`, then returns.
  - The success envelope (`resumed`, `dropped`, `held`) is never written.
  - `c.ensureWatchdogSpawned()` is skipped even though B's pane was recreated.
  - Its own comment says the spawn runs "after Resume returns without error".
- `internal/battencli/wire.go:1397-1401` takes the same error path.
  - It logs the warning, returns the error, and never reaches the "reed resume of the task worktree finished" log line.
  - The caller therefore abandons the run for one refused strand.
- The review asked for the joined error "so the caller still sees them".
  - Both callers discard the partial result, and the CLI discards the watchdog spawn.
  - The fixer's own `Resume` doc comment promises "beside the result", which no caller reads.
- A change that avoids this:
  - Keep the joined error but make `reedcli` write the envelope and spawn the watchdog before it reports the error, or
  - carry the refusals in `ResumeResult` and return a nil error.
- The fixer did not read these callers before choosing. The review's `fix` told it to read them first, as an unverified fact.

**F1, F3, F4 and F5: no finding.**
- F3: a revived strand takes its mark from the current policy.
  - A line that starts nothing, switch off, or no tenter binary gives false. No pane scope is needed in those cases.
- F5: the merged table's required-scope rows set `PATH` and the bus variables exactly as the deleted test did.

Tool calls: none; the context already held every file read.
Throwaway repositories: none created.
