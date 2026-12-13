```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the change set that fixes the round-1 review findings.

No BLOCKING findings. I traced the changed functions and their callers, including the arbiter paths: the driver report path and the step envelope both lie lexically inside the worktree, so the new containment check admits them.

1. **MEDIUM** — `internal/loomcli/brokerrun.go`, `runBrokeredUngatedStart`, the `ErrNotStarted` branch (`return brokeredResultOf(result)`): a tented start that never became ready loses its cause.
   - The host drops `err`, so the recorded result carries only outcome and run directory, with no `StartError`, setup-screen mark or way forward.
   - The caller's `startBrokered` then builds a new bare `brokered run … started no strand: … never became ready` error. It never matches `ErrSetupScreen`.
   - So a tented `gatefixer` spawn that ends on the provider's setup or login screen is now marked transient and retried. `markTransient` leaves that case unmarked, since only the operator can clear the screen.
   - Before this change the host recorded `failedRun("%v", err)`, which carried the whole text.
   - The F10 fix key asked for "no Error". Keeping that, the start error text and the setup-screen mark could travel in separate result fields.

2. **LOW** — `internal/shuttleengine/stop.go`, `stopRecorded`, the broker branch: it ends any listed strand, including a dead one that is not removable.
   - The `StopStepRuns` doc, which a brokered step stop also goes through, says "A run of the step whose strand is dead but not removable has its record stopped. No strand is removed".
   - A listed strand with `Live: false` now gets an `End` request, unless the run is held by the session-holder check first. That doc sentence is stale for the brokered runner.

3. **LOW** — `internal/loomcli/brokerrun.go`, `recordRunStrand` comment ("only the list loses the strand until then"): the comment understates what a failed strand write costs.
   - For a no-prompt open, or any unawaited start, the run is recorded `done` at once, so the strand never appears on it.
   - `openBrokered` then fails with "ended with no strand" while the session stays live.
   - For an awaited run that ends non-done, `startBrokered` reports `ErrNotStarted` although the agent did run.

Tests: from reading them against the changed code, the added rows and assertions would fail with their defect in place, which matches the parent's red checks. I ran no tests.

Tool calls, none of which created a throwaway repository:
- `driverreport.go`, plus a grep of the `shedrun` and `loomengine` path functions: where the arbiter's report and envelope files lie was not in context.
- A grep of `wait.go` and `protocol.go`: whether a not-ready result carries an outcome, and whether `readLine` preserves the deadline error, were not in context.
- A grep of `BrokerDial` and `access.go`: whether the broker's `retryCap` can be zero under the new connection deadline was not in context.
