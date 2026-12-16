```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: I ran each changed function and branch on a concrete input, including the failure path of each call it makes.

**Cases run**

- **`hostwait.Gate.Wait`, probe nil.** A 2m wait with a nil limit sleeps the whole remaining wait, as before. With a limit, the 30m cap check is unchanged. Correct.
- **`Gate.Wait`, probe answers on the first read.** It returns waited 0 and calls `NoteSuccess`, and the record is cleared. Correct.
- **`Gate.Wait`, probe answers after two misses.** On a 4m wait it naps 1m twice, then clears the wait and returns 2m. Correct.
- **`Gate.Wait`, `NoteSuccess` fails after the probe answers.** The error comes back as a plain err. `awaitHost` logs it and the call goes ahead. Correct.
- **`Gate.Wait`, limit 0 and probe false.** It probes once, then refuses with `OutlastsLimitError{Remaining}` without sleeping. Correct.
- **`Gate.Wait`, accounting of `waited` with a probe.** It adds only `nap` and leaves out the probe's own time. Not correct: see finding 1.
- **`awaitHost`, empty host or an unbuildable gate.** It returns ungated and never probes. Correct.
- **`awaitHost` with no installed limit and spent 30m.** The limit becomes `max(0, 30m-30m)` = 0, so the call is refused. Correct.
- **`awaitHost` under the unslept hold with an installed 10m limit.** The hold wins and the limit is 0. Correct.
- **`probeHostWithLsRemote`, exit 0.** Returns true. Correct.
- **`probeHostWithLsRemote`, "Could not resolve host", exit 128.** `IsTransportFailure` reads it as a transport failure, so the probe returns false. Correct.
- **`probeHostWithLsRemote`, authentication failure exit 128.** It counts as an answer and the wait is cleared. This is by design, since the network works. Correct.
- **`probeHostWithLsRemote`, deadline hit.** `runAttempt` returns a `*GitError`, so the probe returns false. Correct.
- **`probeHostWithLsRemote`, stall.** stalled is true with a nil err, so the probe returns false. Correct.
- **`probeHostWithLsRemote`, freeze refusal or a spawn error.** err is non-nil, so the probe returns false. Correct.
- **`probeHostWithLsRemote` under a standing admission.** `pauserecord.Network` marks the probe in flight and does not wait. Correct.
- **`AwaitRemoteHost`, origin with no URL.** `configuredURL` returns "", so the host is empty and there is no wait. Correct.
- **`AwaitRemoteHost`, wait longer than the agent's cap.** The refusal is dropped, the lock is taken, and calls under the lock are refused as owed. Correct.
- **`AwaitRemoteHost` while another repository's lock is already held.** The code repository's lock comes first, then the records repository's `HoldRemoteRefs`. The limit is 0, so the second take does not sleep. Correct.
- **`HoldRemoteRefs`, `AcquireWriteLock` fails.** The gate is left and no unslept hold was taken. Correct.
- **`HoldRemoteRefs` release.** The order is unslept hold, then lock, then gate. Correct.
- **`TryHoldRemoteRefs`, not held, with and without an error.** Returns `(nil, false, err)` and takes no hold. Correct.
- **`TryHoldRemoteRefs`, held.** Takes the hold, and the release drops it before the lock. Correct.
- **`runCoreWithin` loop after a pause.** spent carries across iterations, and the probe runs inside `awaitHost` before the call's own `Network` mark. Correct.
- **Reconcile retries under the lock.** They sleep `RetryInterval`, not the refused error's Timeout (`originreconcile.go:57-81`). So a refusal does not turn back into a long sleep under the lock. Correct.
- **Tests: `TestGate_AProbeTheHostAnswersEndsTheWaitForTheWholeMachine` rows.** For each row I hand-checked the waits, the probe counts and the next wait (2m, 2m, 8m, 2m). Correct.
- **Tests: the two rows of `TestRunGit_ACallWhoseHostWaitOutlastsTheLimitRunsNoGit`.** Each probes once, refuses with Timeout 2m, and leaves the record at 2m. Correct.

**Findings**

1. **LOW, design. `internal/hostwait/hostwait.go:107-125`. Probe time is not counted against a wait's limit.** `Gate.Wait` adds only `nap` to `waited` and never counts the time the probe itself took.
   - Each probe can take up to `probeDeadline`, 20s (`internal/gitexec/hostgate.go:34`).
   - So the limit (the keep-warm cap, or the new `hostwait.LongestWait` default) undercounts real blocking time by up to 20s per probe. A wait other processes keep lengthening can run up to about 30 probes × 20s past the 30m bound.
   - A call refused under the unslept hold is not refused at once, as `_lym/landing/summary.md:23` says. It first spends up to 20s on its probe, and does so while holding the remote-refs lock, and each reconcile retry pays that again.
   - Fix: measure the probe with `g.Now()` and add it to `waited`, or state the overhead in the docs and the summary.

No throwaway repository was created.

Tool calls:
1. `internal/pauserecord/hold.go` `Network`/`Admit`, `internal/gitexec/transport.go` `IsTransportFailure`, and the head of `runSpawning`. My context lacked how the probe behaves at the pause gate and how its classification reads.
2. The `runAttempt` deadline and stall returns, the `fetchRemote` constant, and the reconcile retry sleep. My context lacked whether a timed-out probe could read as an answer, and whether a retry under the lock sleeps the refusal's Timeout.
