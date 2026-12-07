```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds that broke before or guards something critical, find the test that pins it, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it**

1. `runpusher.BoardDoneWrite` marks the run's board entry done, counts a missing entry as done, and returns any other error.
   - Pinned by `TestParentPush_PlainRunsOnThePrime`. Its done-write steps go through the fixture's `BoardDoneWrite` (`internal/loomcli/parentpush_integration_test.go:229`, `:538`, `:639`).
   - Those steps include `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` and `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError`.
2. The production wiring `DoneWrite: BoardDoneWrite(hubPath, nil)` in `internal/runpusher/parentseams.go:303`: none. The only test that reaches a parent target's done write is the parent-push fixture, and it swaps the seam out (`parentpush_integration_test.go:228-230`).
   - If the seam stopped being wired (nil), the call at `:639` would panic, so that case is still caught.
   - A wrong hub path or a wrong backoff argument in the wiring is no longer driven by any test.
3. `boardengine.OpenHub` refactored over `boardengine.HubConfig`. It must still set the board `Path` and apply `ApplySkipEnv`; otherwise a board write lands in the wrong place or pushes when it should skip.
   - Pinned by the callers' live tests: `internal/configcli/configcli_integration_test.go:785`, `internal/slackcli/wiring_test.go:133` and `internal/reportcli/convergence_integration_test.go:101`.
   - Through `BoardDoneWrite`, it is also pinned by `TestParentPush_PlainRunsOnThePrime`.
4. `landingshed.ParentLockDeps.Sleep` wired into `parentGuard.sleep` (`internal/landingshed/parentguard.go:33`): not critical. Production leaves it nil, which keeps the real timer.
   - The guard's use of `sleep` is pinned at tier0 in `internal/landingshed/parentguard_test.go:88`, `:149`, `:186` and `:215`.
   - If the deps-to-guard line broke, the queue fixture would only run slower. That is no finding.
5. The split queued-Finalize flows: no behaviour is added. Each new top-level test is a broad, multi-phase flow over its own hub, not a narrow test.
   - The spent-fixer phase of `TestFinalizeQueue_BisectionStops` (`internal/loomcli/finalize_queue_bisect_test.go:197-212`) now adds its own member `fourth`. It still drives a batch whose leader is blamed, so it is not vacuous.

**Findings**

- **LOW, design.** `internal/loomcli/parentpush_integration_test.go:228-230`: the parent-push fixture replaces the production done write with its own `BoardDoneWrite(f.h.Path, …)`.
  - As a result, no test drives `parentSeams`'s real `DoneWrite` wiring (`internal/runpusher/parentseams.go:303`).
  - A wrong hub path or backoff argument there would go uncaught. A failed done write leaves a landed run's board entry not done, which is run state.
  - Fix: keep the production seam and shorten only its backoff, for example by passing the backoff sleep through the target or the deps that `parentSeams` reads. Alternatively, keep one step that runs the unreplaced production `DoneWrite` on a board whose origin accepts pushes.

No narrow-test redundancy findings.

Tool calls:
- grep of `_test.go` files for `pusherDeps(`, `parentSeams(` and `DoneWrite`: my context did not show whether any test other than the parent-push fixture drives the production done-write wiring.

No throwaway repositories created.
