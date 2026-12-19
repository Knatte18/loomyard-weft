```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Per change → decision it traces to**

- **C1. farmkit state waits** (`lymnet/testkit/farmkit/farmkit.go`): `awaitState`, the bind wait in `start` and `WaitState` now wait on file events instead of a 5 ms poll. Traces to Goal "Replace each fixed sleep or poll interval in its tests with a wait on the event it stands for". These are helpers that farmlive's tests reach.
- **C2. farmlive `waitUntil`** (`internal/farmlive/support_test.go`): waits on fswatch events with a backstop. Its new `dir` argument at every call site in the ownuser, peerservice and update tests is a forced edit. Traces to the same Goal point.
- **C3. releaseprobe loop** (`internal/farmlive/releaseprobe_integration_linux_test.go:97`): the 10 ms loop now goes through `waitUntil`. Traces to the same Goal point.
- **C4. peerservice test waits:** `stayLinked` replaces the fixed `time.Sleep(3 * peerRecheck)`, plus `lockedBuffer.waitFor`, `newLockedBuffer`, `roundLine`, `meetingsDir` and `LYM_LOG_LEVEL=debug`. Traces to the same Goal point.
- **C5. Debug line in `lymnet/peerservice/release.go:33`:** forced by C4, since it is what makes a link round observable. The Limits do not forbid it: the test still runs a real service, and nothing is replaced by recorded behaviour.
- **C6. Figures table in `_lym/landing/summary.md`:** traces to Goal `## Measure`.

**Per decision → changes that build it**

- **Goal, the context paragraph** (farmlive is costliest, mostly `sleep_seconds`): a premise, nothing to build.
- **Goal, replace each fixed sleep or poll interval:** C1–C5. It is only partly built: see F1.
- **Measure:** C6. Before and after rows are given for both tiers.
- **Limits, a real listener is kept:** C1–C4 all keep the real listener, farm server or peer service.
- **Limits, add no test function:** no `Test` function is added. The new functions are helpers.
- **`Added after Discussion` entries:** the record has none.

**Findings**

- **F1. MEDIUM, scope.** Location: `lymnet/testkit/farmkit/farmkit.go#awaitState`, at the `watch.Watch(filepath.Dir(paths.State), …)` call and the `time.Sleep(5 * time.Millisecond)` fallback at line 179.
  - On the first start of a listener at fresh paths, the bind wait still polls every 5 ms. The farm directory (`&lt;ShortDir&gt;/farm`, from `farmlisten.NewPaths`, `lymnet/farmlisten/state.go:35-38`) does not exist yet, because `farmlisten.Run` creates it only on entry (`lymnet/farmlisten/run.go:109`, `os.MkdirAll(filepath.Dir(opts.Paths.Lock), …)`). `start` launches `Run` in a goroutine and calls `awaitState` at once, so `watch.Watch` usually fails and `replaced` stays nil for the whole wait.
  - That leaves a fixed poll in a helper farmlive reaches through `StartListener` and `StartOnAddressFrom`, where an event was available: farmlive's own `waitUntil` covers the same case by watching the parent until the directory appears (`support_test.go`, "Until dir exists its parent is watched").
  - Evidence: the diff hunk of `farmkit.go` at lines 150-180; `lymnet/farmlisten/run.go:109`; `lymnet/farmlisten/state.go:35-38`.
  - Fix: in `awaitState`, when the state record's directory does not exist, watch its parent until the directory appears, then watch the directory, as `waitUntil` does. Keep the 5 ms poll only for when neither can be watched.

Checked and not a finding: `RestartListener`'s `time.Sleep(50 * time.Millisecond)` retry (`farmkit.go:208`). It waits for the kernel to release a port held in `EADDRINUSE`, which offers no event to wait on, so it falls outside "a wait on the event it stands for". `pollkit.Until`'s sleep is reached only through `waitUntil`'s fallback for a directory that cannot be watched.

No throwaway repositories were created.

Tool calls:
1. Grepped farmlive's testkit imports, and `time.Sleep` and tickers in the execkit, lymbin, pollkit and netkit helper files. The manifest covered farmkit but not the other helpers farmlive imports, which I needed for the scope check on remaining sleeps.
