```yaml
lens: code-tests
outcome: reported
```

Restating my task: the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it:**

- **The four farm-rig tests leave the task gates and still run at landing**, through the `//lym:only parent-align finalize` markers in `farmrun_integration_linux_test.go:458,672,714` and `farmpython_integration_linux_test.go:208`.
  - The marker parsing and partition are pinned outside this diff by `internal/impactset/only.go` (`FindOnlyTests`) and `internal/gatecore/marked.go`.
  - A misplaced marker fails the gate as a `GuardMisplaced` error (`only.go:36`), so a wrong placement cannot silently drop a test from landing.
  - No new test is needed. Which tests carry the marker is a review-discipline choice, like the existing `cmd/lym` guard markers (`pattern/PATTERN-test-speed.md:166-171`).
  - Pinned.
- **A build that fails without timing out reports no timeout, and only a build that outlives its timeout prints the timeout line.** This is the A01 flake fix.
  - Pinned by `TestRunBuild` in `internal/gatecli/tierrun_test.go:256-337`.
  - The `ABuildThatOutlivesItsTimeout` row keeps the 200 ms unit and asserts the presence of `BuildTimeoutLine(200ms)`.
  - The other rows assert the absence of `BuildTimeoutLine(1m)`, which is the line their own unit would print. The check is still sound.
  - Rerun counts and crash announcements are unchanged.
  - Pinned.
- **A joining call renews a held run's lease, so the run outlives the first call's lease.** The joining call's cap is now computed.
  - Pinned by the first step of `TestGateTest_DetachedRun_FrontLifeCycle` (`detachfront_integration_test.go:511-523`).
  - The step asserts `second.Deadline.After(first.Deadline)`, and `requireLive` after the joining call ends past `first.Deadline + joinMargin`.
  - The new `t.Fatal` on a missing lease (`:512-514`) only makes a precondition failure clearer.
  - Pinned.
- **A tier that outlives `timeout_min` is killed with the timeout line.** The unit drops from 3 s to 1 s.
  - Pinned by the row at `test_integration_test.go:1092-1101`, which asserts `FindTierTimeout` gives tier0, exit 1, and both processes gone.
  - Whether its precondition, that the stand-in records itself in time, races real time is outside this lens.
  - Pinned.

**Narrow tests the diff adds:** none. The diff adds no test function, subtest or table row. It only changes the waits of existing rows.

Findings: none.

Tool calls: none. I created no throwaway repository.
