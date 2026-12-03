---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/run_test.go#gatedRunWithNotice
    summary: The onceStepClock step blocks on noticeSent with no bound, so a regression that makes either send sleep on the run clock deadlocks the test until the go test timeout instead of failing it.
    fix: "In gatedRunWithNotice, make afterNotice's wait for noticeSent bounded only as a failsafe: in the started branch, select on <-noticeSent and on time.After(30 * time.Second); on the timer, call t.Errorf(\"the notice Send did not return: a send slept on the run clock while the step held it\") and return, so the step goes on to append STOP:turn2 and Wait ends. t.Errorf is safe from the Wait goroutine the step runs on. The timer never fires on a passing run, since the notice Send takes no clock sleep on paneReed and fakeEngine. Unverified: that the test still fails once sendMu is broken, since the change leaves the order and whole-line assertions as they are."
---

### [LOW] A send that sleeps on the run clock deadlocks the gated notice helper

**Location:** `internal/shuttleengine/run_test.go#gatedRunWithNotice`

**Issue:** The step `onceStepClock` runs on the first clock `Sleep` waits on `noticeSent` with no bound once `noticeStarted` is closed.
On today's fakes, the first `Sleep` is Wait's poll sleep (`wait.go:491`), after the re-prompt has released `sendMu`.
`paneReed.CapturePane` always shows the typed text, and `fakeEngine` is no `SessionCycler`, `InputBoxReader` or `TextPaster`, so neither send reaches a clock sleep.
Two regressions would turn that into a hang:

- The re-prompt's `typeVerified` reaches `sc.clock.Sleep(sendVerifyInterval)` (`run.go`, the verify loop) after its first key. The step then runs on the Wait goroutine while it holds `sendMu`, and the notice goroutine waits on that lock.
- The notice `Send` calls `clock.Sleep` while the step is blocked. `sync.Once.Do` holds that caller until the step returns.

The summary's claim that a notice that never started cannot block the run holds.
The helper's other failure paths hang until the `go test` timeout instead of failing with a message.
This is LOW: neither path can be reached on the current fakes, and 900 runs of the changed test pass.

## Handler checks

No lens finding was rejected. These checks raise no finding:

- Root-Cause trailer: no commit in the range carries one. The parent's added entry "No bug fixed: the flake is the test's own race" records that the range fixes no product defect, so the rubric's Root-Cause rule asks for no trailer here.
- Claims in the change description and commit message match the code:
  - The quoted refusal text matches `gateHoldRefusal` (`gatehold.go:50`) wrapping `ErrSessionBusy` (`send.go:23`).
  - `noticeSender.deliver` (`internal/seatengine/notice.go:174`) retries `ErrSessionBusy`.
  - The first gate evaluation's hold ends before the re-prompt is sent (`wait.go:1937-1941`, then `handleGatedBoundary`).
  - The hang-free failure claim covers only a notice that never started, which holds.
- Merge danger: `two-way` and `tests` fit, because the diff touches one `_test.go` file and no record, config meaning, data or outward push.
- Ran `lym gate test ./internal/shuttleengine -- -run TestRun_Send_ConcurrentSendsTypeInSequence -count=300`. All 900 runs passed (3 per count), so the subtest no longer flakes on the timing it used to depend on.
- Lock detection: if `sendMu` were broken, the notice goroutine started inside the re-prompt's first key would interleave through `paneReed`'s `runtime.Gosched` yields. `assertWholeLines` or the new order check would then fail. This detection depends on scheduling, as the two-sends subtest already did at the base, so it raises no finding.
