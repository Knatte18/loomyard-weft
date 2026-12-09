```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1, F2 and F3, all fixed as proposed.

**Findings**

1. LOW, `internal/gitexec/hostgate.go`, the `SetHostWaitLimit` doc comment (line 31: "limit runs at most once per remote call, and only when a wait stands").
   - **Summary:** The F2 loop makes this stale. `awaitHost` now wraps the installed limit in a fresh closure on every iteration, and `Gate.Wait` calls it whenever a wait stands. A call a pause holds repeatedly can therefore ask the installed function once per iteration.
   - **Evidence:** `awaitHost` builds `limit = func() ... (*installed)()-spent` each pass. `runCoreWithin` loops while `held &gt; 0`.
   - **Production impact:** None. The `cmd/lym` limit is a `sync.OnceValue`, so the cap is resolved once per process.
   - **Gap:** The documented contract for any other installed limit no longer holds. The fix did not touch this comment, so it now disagrees with the loop. Either change the comment to "at most once per host-wait read, and only when a wait stands", or state that the installed function should be cheap to repeat.

**Proposals with no breaking case**

- **F1:**
  - **Fallback is bounded:** `KeepWarm` answers `DefaultAwaitCap` whenever `LoadConfig` or the engine set does not resolve. An empty `configengine.Dirs` therefore yields either the template caps or that fallback, and both are bounded.
  - **Lazy resolution:** `cmd.Context()` is still valid inside the `OnceValue`, because the cobra command outlives the call.
  - **No test regression:** The early returns are unchanged for an empty strand, an internal command and a detached child.
- **F2:**
  - **Pause held again:** The loop handles a pause that returns while the call is unmarked. It holds again, `done()` runs, and the loop goes round.
  - **Budget:** The `max(0, limit-spent)` budget is right. With `waited+remaining &gt; longest`, a zero budget refuses any standing wait.
  - **No limit installed:** `limit` stays nil and `total` still accumulates harmlessly.
  - **`started`:** It is the last iteration's read, which is the call's start.
- **F3:** The comment additions match the reviewer's verified use of `timing.Ceiling` for `NetworkWaitCeiling`.

Throwaway repositories created: none.

Further tool calls: none. My context already held every changed file.
