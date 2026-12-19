```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes, one concrete case at a time.

**Per function and branch: the case I ran, and the result**

- **`waitUntil`, dir exists** (`internal/farmlive/support_test.go`): watches the dir, checks `done`, then waits for an event or the 1 s backstop. A change between opening the watch and the check still wakes it. Correct.
- **`waitUntil`, dir missing but parent present** (for example a kept dir before `keep` makes it): watches the parent. The dir's create event sets `target` to the dir, which closes the parent watcher and opens one on the dir before `done` is checked. Correct.
- **`waitUntil`, dir and parent both missing:** `fswatch.Watch` errors, so it falls back to `pollkit.Until` for the time left until the deadline. Correct, though it polls.
- **`waitUntil`, dir replaced in place:** `target == watched`, so it keeps a watcher on a dead inode and only the 1 s backstop catches the change. That adds latency but no wrong result. No call site I read replaces a whole dir: `Deploy.keep` (`lymnet/farmlisten/deploy.go:180`) and `WriteRelease` write files inside a dir that already exists. Correct.
- **`waitUntil`, deadline passes:** checked after `done` is false; the last wait can run up to 1 s past the deadline before `t.Fatalf`. Correct.
- **`waitUntil`, /proc exe case:** the condition lies outside the watched dir. After the restart, the new process's link writes the meeting record in `peers/` (`RecordMeeting`, `lymnet/peerservice/link.go:173`), which wakes the wait; otherwise the backstop does. Correct.
- **Other `waitUntil` call sites** (refusal in `PinDir`, link end and open via `dropLink`/`RecordMeeting` in `peers/`, install via `Dir(Lym)`, removal of the previous binary, pins, `ReleaseDir`, kept dirs, marker): each change lands in the dir that is watched. Correct.
- **Release-probe wait:** `FileSHA256` errors still fail the test through `mustDo`, as the old `t.Fatal` did. Correct.
- **`lockedBuffer.Write` and `waitFor`:** the signal goes into a buffered channel of capacity 1 while the lock is held. The waiter's `String()` blocks until the write ends, and a merged or stale signal only costs one extra check. Correct.
- **`stayLinked`, when `Release.Lym == ""`:** no line is logged, so the wait fails loudly at the deadline. Correct.
- **`stayLinked`, normal case:** returns as the third new `roundLine` is logged. That line sits at the top of `pushRelease` (`lymnet/peerservice/release.go:33`), before the push decision and `SendRelease`. So the decision of the last counted round has not happened yet when `receiver.pushes()` / `sender.pushes()` is read. Only two of the three rounds the doc comment counts are covered. **Not fully correct** (F1).
- **`awaitState`, `ended` nil (`WaitState`):** a nil channel is never ready in either select. Correct.
- **`awaitState`, state dir missing at the start:** on a fresh start, `Run` makes the farm dir (`lymnet/farmlisten/run.go:109`). The watch fails, `replaced` is nil, and it polls every 5 ms for the whole wait. The result is correct; whether a poll left in place is a scope gap is for the other reviewers.
- **`awaitState`, `ReadState` error:** `t.Fatalf` with the same message as before. Correct.
- **`awaitState`, `ended` closes during the wait:** the inner select wakes, the top of the loop returns false, and `start`'s `select &lt;-done` sets `failed = ended`. `ended` is assigned before `close(done)`, so the value is visible. Same as before. Correct.
- **`awaitState`, the minute passes:** returns false, and `start` fails with the old message `"the listener on %s never bound; …"`. If `done` closed at the same moment, it now returns `failed` instead of failing the test, which is the earlier and more exact report. Correct.
- **`start`, bind failure:** `Run` returns the bind error, `done` closes, and `failed` is that error. `RestartListener`'s `EADDRINUSE` retry gets it as before. Correct.
- **`start`, `Run` returns nil before binding:** `failed = nil`, so it is treated as bound. That is unchanged from before. Correct, as before.
- **`WaitState`, holds and times out:** returns the record, or fails with the same message as before. Correct.

**Findings**

- **F1 — LOW, design.** `internal/farmlive/peerservice_integration_linux_test.go#stayLinked`. `stayLinked` returns as the third new weighing line is logged. That line is written before the push decision and the send (`lymnet/peerservice/release.go:33`, ahead of `HeldRelease` and `SendRelease` at lines 34–52). So a push in the last counted round has not been decided when `pushes()` is read, and the doc comment's claim "so the rounds in which it could push to its peer have passed" holds for two rounds, not three.
  - Evidence: `release.go:28-52`, and `link.go:290-321` (`writeLink` runs `pushRelease` synchronously each round).
  - Fix: wait for `from+4`. Rounds are synchronous, so each later line follows the earlier round's decision and send. Alternatively, reword the doc comment to claim only the rounds before the last line.

Tool calls:
1. Grepped for `ErrInstalled` users and read `peerMachine.stop`/`linked`, to confirm how the receiver restarts and which meeting record `linked` reads; the manifest lacked both.
2. Read `runDiscovery` in `lymnet/farmserve/peerservice.go:196-225` and the `awaitInstalled` helper, to trace the restart path behind the /proc wait; the manifest held only the diff hunk.

I created no throwaway repositories.
