```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens review of the test-only diff to `internal/shuttleengine/run_test.go`.

**Critical behaviours and the tests that pin them**

- **The per-run send lock: in-process sends on one run type one after the other, each Escape followed at once by its own text.** Pinned by `TestRun_Send_ConcurrentSendsTypeInSequence`:
  - The subtest "two concurrent sends" covers two `Run.Send` calls.
  - The subtest "a send beside a gated re-prompt" covers a `Run.Send` beside `sendWithin`. The notice goroutine starts while the re-prompt holds `sendMu` (`run_test.go:2875-2881`). Without the lock, `paneReed`'s `runtime.Gosched` yields would interleave the two sends, or type the notice first. `assertWholeLines` would then fail, or the new order check at `run_test.go:2977` would.
  - Both subtests detect a broken lock through scheduling, so detection is likely but not certain. The diff did not change that.
- **A send is refused with `ErrSessionBusy` and types nothing while a gate entry runs.** Pinned by `TestGate_HoldsWriterInputWhileEntryRuns` (`gate_test.go:1068-1104`) and `TestGate_HoldRefusesSendPastTheIdleWait` (`gate_test.go:1106-1127`). Before the diff, the changed subtest sometimes ran into this refusal by accident; it now steers clear of it. The behaviour stays covered by these two tests, so no coverage is lost.
- **A busy re-prompt or a concurrent notice spends no gate attempt.** Pinned by the same subtest: it asserts the baseline has exactly one attempt (literal at `run_test.go:2961`) and that the run with a notice has the same count (`run_test.go:2971`).

**Findings:** none.
- The diff adds no new test. It changes one helper and one assertion inside an existing broad test, so no narrow test is left that a broad test could absorb.
- It adds or fixes no product behaviour, so no critical behaviour is left without a test.
- The new assertion at `run_test.go:2977` tightens the old "notice typed once" check rather than loosening it.

Throwaway repositories created: none.

Tool calls:
1. grep for gate-hold references in `internal/shuttleengine/*_test.go`, to find which test pins the gate-hold refusal; the manifest held no gate-hold test.
2. Read `gate_test.go:1060-1175`, to confirm those tests assert `ErrSessionBusy` and that nothing gets typed.
