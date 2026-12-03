```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff to `internal/shuttleengine/run_test.go`.

**What I ran, function by function**

- **`paneReed.SendKey`, `onFirstKey` nil** (the baseline call with an empty notice, and the "two concurrent sends" subtest): the `Do` call is skipped and the method behaves exactly as at the base. Correct.
- **`paneReed.SendKey`, `onFirstKey` set, first key being the re-prompt's Escape:**
  - The call is on the Wait goroutine, which holds `sendMu` through `sendWithin` (`send.go:1035`).
  - `firstKey.Do` closes `noticeStarted` and starts the goroutine. The goroutine blocks on `sendMu` in `Run.Send` (`run.go:1345`).
  - The re-prompt's Escape and text then land.
  - Correct.
- **`paneReed.SendKey`, later keys** (the notice's own Escape, from the notice goroutine): `Do` has already run, so the key passes through. There is no double close of `noticeStarted`, which runs only inside `Do`. Correct.
- **`gatedRunWithNotice`, notice `""`:** both channels close up front, so the step's `afterNotice` and the one after `Wait` both return at once. `noticeErr` is the "never sent" error, which the subtest discards (`alone, _, _`). Correct.
- **`gatedRunWithNotice`, notice set, happy path:**
  1. Wait tick 1 reads `STOP:turn1`.
  2. `handleGatedBoundary` runs `evaluateGate`, whose hold spans only the closure (`wait.go:1937-1941`). It fails the gate.
  3. `sendWithin` sends the re-prompt, and its first key starts the notice goroutine.
  4. `typeVerified` (`run.go:1877`) on `fakeEngine` takes neither the box path nor the paste path. `paneReed.CapturePane` shows the typed text at once, so the send returns with no `clock.Sleep` and releases `sendMu`.
  5. The first `clock.Sleep` is Wait's poll sleep (`wait.go:491`). The step sees `noticeStarted` closed and blocks on `noticeSent`.
  6. The notice `Send` takes `sendMu` and finds no gate hold, since it ended before the re-prompt. It types with no clock sleep, because no `SessionCycler` path is taken, then closes `noticeSent`.
  7. The step appends `STOP:turn2`. Tick 2's evaluation passes and finalizes, so `Gate.Attempts` is 1.
  8. The calls come out in the asserted order: Escape, re-prompt, Escape, notice.

  Correct.
- **`gatedRunWithNotice`, notice set, re-prompt never types** (for example, the gate never fails): the step's `select` takes `default` and appends `STOP:turn2`. Wait ends, and the `afterNotice` after it falls through as well. The returned `noticeErr` is the sentinel, which the subtest reports with `t.Errorf`. `assertWholeLines` then calls `t.Fatalf` on the count, so nothing hangs. Correct, matching the comment at diff lines 44–45.
- **Data race on `noticeErr`:** it is written only by the goroutine, before `close(noticeSent)`. The main goroutine reads it only after `afterNotice`, which waits on `noticeSent` whenever the goroutine started. If the goroutine never started, nothing writes it. `reed.onFirstKey` is assigned before `Wait` starts any goroutine. Race-free.
- **Subtest order check `typed[1] == "SendText:"+notice || typed[3] != "SendText:"+notice`:** `assertWholeLines` has already checked the length is 4 with a fatal, so the indexing is safe. The condition rejects the notice first, and rejects any third-position text other than the notice. Correct.

**Findings**

1. **LOW, design.** Location: `internal/shuttleengine/run_test.go`, the `onceStepClock` step in `gatedRunWithNotice` (diff lines 56–59). A regression that makes a send sleep on the run clock hangs the test instead of failing it.
   - If the re-prompt's `typeVerified` ever reaches `sc.clock.Sleep(sendVerifyInterval)` after its first key (`run.go`, the verify loop), the step runs on the Wait goroutine while it holds `sendMu`. That happens, for example, when delivery is not seen at once. The step then waits on `noticeSent`, and the notice goroutine waits on `sendMu`: a deadlock until the `go test` timeout.
   - The same hang follows if the notice `Send` ever calls `clock.Sleep` while the step is blocked. `sync.Once.Do` makes concurrent callers wait for the running `step`. That would happen, for example, if `fakeEngine` gained an idle wait.
   - Neither path is reachable on today's fakes, because `paneReed.CapturePane` always shows the typed text and `fakeEngine` is not a `SessionCycler`. The hang-free claim therefore covers only "the notice never started".
   - Evidence: `run.go:1877`–`1950` (the verify-loop `Sleep`), `send.go:1035`, and the `onceStepClock.Sleep` once in `run_test.go`.

No other findings.

Tool calls: none; everything this lens needed was already in my context. I created no throwaway repositories.
