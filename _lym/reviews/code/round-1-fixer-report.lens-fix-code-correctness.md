```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the changed code in `overviewweave.go` and `overviewweave_test.go` for correctness.

**Findings**

1. **LOW** — `agentsOfBatch` in `internal/battencli/overviewweave.go`: an agent with an unknown start can take the final status from the agent that began last.
   - **Input:** batch 2 has `Kind: "recovery"`, is not terminal, and has `ForkTranscripts: [agent-0]` and `RecoverySessions: [r1]`. The fork's session transcript is gone from `sessions`, so the fork's `Start` is zero. `r1` is found and has a real `Start`.
   - **Trace:** `compareAgentStarts` sorts timed agents first, so the order is `[recovery 1, fork 1]`. The last element is the fork, so it gets `Outcome: ""`, meaning it shows as running, and `recovery 1` shows `ended`. A terminal batch gets the same wrong result: `done` lands on the fork.
   - **Before the fix:** forks were always listed before recoveries, so the last recovery carried the status.
   - **Why it matters:** `FileState.ForkTranscripts` names transcripts that can be missing from the located sessions. When they are, the running recovery is mislabelled.
   - **Possible repair:** treat an unknown start as "earlier than" a timed agent when it comes from a fork transcript. Or fall back to record order (forks, then recoveries) when any start is zero.
   - **Test gap:** no test row has a fork with an unknown start next to a timed recovery. The case is reachable but not critical, which is why I rate it LOW.

**Checked, no defect**

- **`weaverAgents` / `attemptSession`:**
  - A zero `until` is unbounded.
  - A session with a zero `Started` is excluded when `from` is non-zero.
  - An empty `StrandName` returns -1.
  - Each session is marked used once.
  - `BeganAt` is stamped before `StartGated` in `internal/weaverengine/run.go`, and RFC 3339 truncates downward, so the window's lower bound is sound.
- **`masterAgent`:**
  - Empty `SessionID`, the current master, recovery ids and duplicates are all skipped.
  - `Start` takes the earliest nonzero start.
  - The test row expects 1025 fresh tokens and a start 120 minutes ago.
- **`websterLive`, `weaverLive`, `isLive`:**
  - An empty `MasterSessionID` entry never matches, because `isLive` ignores empty names.
  - Nil batches are skipped.
  - The guard on an empty `RecoverySessions` list prevents an index panic.
- **Callers:**
  - The `live` argument of `weaveSessions.read` is still `[]string`, so both call sites in `overview.go` compile.
  - The gate passed with 1090 tests and 0 failures, including the updated `Merriam` → `master` padding in `TestOverviewRunCells`.
- **Red-check:**
  - The fixer's three breaks made `TestImplementerAgents` fail on the Weaver and webster rows. The `master` gone row stayed green, as expected.
  - I did not run the Weaver or webster rows against each break separately.
- **Live refresh (F7):**
  - Nothing in the tests pins the re-parse of `weaverLive` / `websterLive` sessions. Removing the live lists would not fail any test. Frozen tokens are not critical, so this is not a finding.

**Throwaway repositories created:** none.

**Tool calls:** none. My context already held every changed file.
