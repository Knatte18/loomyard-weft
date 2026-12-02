```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the dry-lane notice diff, listing each critical behaviour and the test that pins it.

**Per critical behaviour, the test that pins it:**

- **Fast-lane ordering after `projectRunGoing` was refactored onto `runGoing`.** A wrong answer here starts the wrong run or a second lane run, so a break lands wrong code.
  - Listed-run case: `TestStartReady_FastLane/AFastLaneProjectWithARunGoingKeepsQueueOrder` (`internal/dobbyengine/starts_test.go:978`). The `busy` run is halted, so it is neither done nor ended, and only `a` starts.
  - In-flight case: `TestStartReady_FastLane/FastLaneProjectsTakeSlotsInQueueOrderOneTaskEach` (`starts_test.go:973`). `l1b` must not go ahead once `l1` is in `d.flights` within the same tick.
  - Both tests fail if `runGoing` loses either branch.
  - The done and ended-entry exclusions came over from the old loop unchanged and the diff does not alter them, so they raise no new coverage duty.
- **The dry-episode record (`State.DryLanes`, kept across a restart and posted once per episode).** The diff leaves this unchanged. `TestStartReady_DryFastLane` (`starts_test.go:1050-1068`) pins it.
- **The new notice wording from `dryLaneLine`.** This is a message the orch reads. A wrong wording lands no wrong code and corrupts no record or run state, so it is not a critical behaviour. `TestStartReady_DryFastLane` asserts the clause for one run going plus a waiter (`starts_test.go:1039`, `1075`) and the waiter-only clause (`starts_test.go:1038`). The plural `&lt;a&gt;, &lt;b&gt; run` branch and the empty `no task of it runs or is released` branch have no test of their own. Under the lens rule a missing test for a single branch is no finding.

**Narrow tests added:** none. The diff extends the existing broad test `TestStartReady_DryFastLane` with a `waiter` task and a `wantRunning` expectation instead of adding a test.

**Loosened check:** none. The third assertion is still exact equality on the whole notice slice (`starts_test.go:1075`). The test's doc comment still says a project whose last task runs is dry too, and the third tick still exercises that: `held` runs and the lane is dry.

**Findings:** none.

Tool calls: none.
