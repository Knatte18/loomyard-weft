```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function or branch the diff adds or changes on a concrete input and checked the result.

**Per function or branch: the case I ran, and whether it is correct**

- `pauserecord.NetworkContext`, background context with no gate installed: `gateFor` returns nil, so it returns 0, a no-op and nil. Correct.
- `NetworkContext`, carried gate with a hub entry live, where `Sleep` cancels the carried context: `WaitUncovered` returns `context.Canceled`, the waiting marker is removed, and it returns a no-op, no in-flight marker and the error. Correct.
- `NetworkContext`, carried gate whose context is already cancelled but no entry covers the slug: the wait returns nil at once, so the call is marked and goes ahead. That matches the doc, since the wait only ends on cancel while it is waiting. Correct.
- `NetworkContext`, carried gate with one carried admission standing: it marks under the carried slug and does not wait. Correct.
- `NetworkContext`, installed gate with `Defer`: `gate.covered()` matches the old `GateCovered()` on the loaded gate. Correct.
- `Network` and `Admit` wrappers: on the background context the installed gate's wait never ends, so dropping the error is safe. Correct.
- `AdmitContext` with a carried gate, when the wait errors: it returns nil and the error, and nothing is admitted. On success it increments and later releases the carried counter only. With neither gate it bumps the process counter, as before. Correct.
- `WithGate` and `gateFor`: every derived context shares one `*carriedGate`, so the admission count is shared across the pass. Correct.
- `gitexec.runCoreWithin`, case 1: the first wait sleeps (held &gt; 0), so `done()` runs; the second wait is cancelled, so it returns exit -1 with a wrapped error. No marker leaks and no host outcome is noted. Correct.
- `runCoreWithin`, case 2: the error it returns is not a `*GitError`. See finding 1.
- `RunGit` → `RunGitContext`, `RunContext`, `RunWithinContext`, `runWithStdinAndEnv`: the background context keeps the old behaviour. Correct.
- `githubclient.RoundTrip`, held request cancelled: it returns nil and the error without closing `req.Body`. See finding 3.
- `gitrepo.NewContext` and `callContext` with a nil context: falls back to the background context. `run`, `runChecked` and `runCheckedWithin` thread the context through. Correct.
- `HoldRemoteRefs`, `tryHoldCommonDirLock` and `pushManyInRound`, admission error: they return before any lock is taken, and `failAll` fails every request. Correct.
- `Bolt.Pull`, admission cancelled: returns before the route or any fetch, with the error wrapped. `pullBoltForCatchUp` returns it raw, so the pass reads it as a refused catch-up. Acceptable.
- `PushPairAnchored`, admission cancelled: returns an empty result and the wrapped error, so `IsPushOwed` is false and `pushOwedForCatchUp` returns it as a catch-up failure. Acceptable.
- `FetchPairTips` and `FetchRecords`: `reader.network` is set before the first `repo()` and `shared` is nil, so every handle carries the context. Correct for the gating; the error path is finding 1.
- `fetchRunForCatchUp`, cancelled while held: misclassified. See finding 1.
- `hubRunVerdict`, cancelled fetch: `judgeAfterCodeTipFetch` keeps the first verdict, and the context is read lazily after `wire`. Correct.
- `wireCatchUpSeams`: the closure reads `c.networkContext()` when it is called, which is after `gateNetworkCalls`. Correct.
- `gateNetworkCalls`:
  - pass in its own process: sets the gate slug as before;
  - in-process pass in a hub: carries a gate derived from `inProcess.ctx`, which `stopOnCancel` ends;
  - in-process pass outside a hub: carries nothing.

  All three are correct.
- `networkContext`, hand pass: returns the background context. Correct.
- `PassGate` and `processGate`: in-flight and waiting markers are named by pid plus a per-process counter, so two passes in one dobby never collide. The `InstallNetworkGate` refactor sets the same fields. Correct.
- `pairteardown.PushRun`, `TakeoversError` branch: drops the context. See finding 2.
- `HandOverOwnedElsewhere`: copies the context. Correct.

**Findings**

1. MEDIUM, design. `internal/battencli/catchup.go` `fetchRunForCatchUp`, and `internal/fabricengine/codetipsettle.go` `fetchFailure`. A pass cancelled while a pause holds its catch-up fetch is reported as an unreachable origin. If the pause has lifted in between, it is reported as a corrupt local repository instead.
   - Evidence: the gate error from `gitexec.go:307-310` is a plain wrapped `context.Canceled`, not a `*GitError`, so `IsTransportFailure` is false.
   - `fetchFailure` (`codetipsettle.go`) then asks origin again through `ListRemote`:
     - while the pause still stands, that wait also ends at once with the cancel, so `fetchErr` comes back and `fetchRunForCatchUp` wraps it in `ErrOriginUnreachable`. `passExitCode` (`drive.go:152`) then returns `PassExitOriginWait`, and the dobby owes a catch-up and an origin stop (`passes.go:679`, `starts.go:758-785`);
     - once the pause has lifted, the `ls-remote` runs and answers, so the error wraps `ErrFetchFailedLocally` with a "run `git fsck`" way forward.
   - No caller checks `errors.Is(err, context.Canceled)`.
2. LOW, design. `internal/pairteardown/handover.go` `PushRun`, `TakeoversError` loop. The `HandOver` call in that loop builds `RunPush{PrimeRecords, BackoffSleep, Notifier}` without `Context`. A catch-up push from a pass that meets another run's takeover therefore pushes the hand-over outside the pass's carried gate, unheld and unmarked. The `TakeoverError` branch just above passes `push` whole, context included. Evidence: `handover.go`, the `HandOver(prime, pending.Slug, ...)` line in the `for` loop.
3. LOW, design. `internal/githubclient/transport.go` `RoundTrip`. The new early return on a gate error returns nil and the error without closing `req.Body`. `http.RoundTripper`'s contract requires RoundTrip to close the body on errors too, so a POST held by a pause and then cancelled leaks its body. Evidence: `transport.go:65-68`.

**Tool calls**

1. Read the hold loop in `gitexec.go` (284-335), `PushRun` in `pairteardown/handover.go` (100-175), and the `IsPushOwed` and `handedOverIsDone` definitions. My context had the diff hunks but not the loop's `done` handling or the classifiers that catch-up push errors pass through.

I created no throwaway repositories.
