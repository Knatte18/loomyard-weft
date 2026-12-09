```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds, which test would fail if it broke.

**Critical behaviours and the test that pins each**

1. Several queued branches of one repository go out in one `git push`. Pinned by `TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush/SeveralBranchesGoOutInOnePush` (`internal/gitrepo/pushround_integration_test.go:596`), through the hook count and the remote tips.
2. A ref the remote refuses (`[remote rejected]`) in a push of several is pushed again alone, and the others land. Pinned by `TestPushRound_.../ADeclinedRefHoldsBackNoOther` (`pushround_integration_test.go:598`). That row covers 4 pushes, `ErrPushRejected` for the declined ref, and the other tips on origin.
3. A client-side rejection (`! [rejected] … (non-fast-forward)` or `fetch first`) in a push of several gets an error built from its own line. That error must classify as `ErrPushRejected`, and the other refs' outcomes stay nil. **None.** If `pushBatch`'s `default` branch broke (`pushround.go`, diff lines 411-413), the rejected ref could read as landed, and `recordLandedPush` would write a tracking ref origin does not hold. That corrupts the run's state. Existing rejection tests (`TestPush`, `TestPushBranch`, `TestPlainPushPrimitives_*`) push one refspec per round, so they reach only the `len(refspecs) == 1` branch.
4. A push of several that fails with no per-ref line (unreachable origin, `src refspec … does not match any`) fails every ref, and no ref is counted as landed. **None.** It is the `len(lines) == 0` case at diff line 406. If it broke, `recordLandedPush` would write tracking refs for pushes that never happened.
5. A failure outcome round-trips across processes as a `*gitexec.GitError` (`roundOutcomeOf` and `takeRoundOutcome`), so the existing classification still applies. Pinned only in part, by row 2's declined ref. That row covers a remote rejection only when the declined ref's goroutine is not the round's holder, so whether it is covered depends on the schedule.
6. Every detached pusher start passes `--round-window`:
   - `runpusher` start: pinned by `TestStart` (`start_test.go:108-111`).
   - board spawn: pinned by `TestSpawnSync_RegistersUnderTheHubOwner` (`spawn_linux_test.go:99`).
   - `fabricengine`'s `pushSpawnCommand`: none, but it is not critical, since a missing flag only drops the window.
7. Round-aligned waits: `TestRun/AFirstAttemptWaitsForTheNextRound` and `TestRun/ASecondPusherWaitsForTheFirstRoundPastTheInterval` (`run_test.go:339,346`). This is timing only, not critical.

No narrow tests were added that one broad test could hold. The new test is a single table test.

**Findings**

- **MEDIUM**, class `design`, location `internal/gitrepo/pushround_integration_test.go:596-599`: no row pins the client-side rejection inside a push of several (behaviour 3). A break would record a tracking ref for a ref origin refused. The fix is a row in `TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush` where one queued branch is behind origin (non-fast-forward). It asserts `ErrPushRejected` for that branch, nil for the others, and the others' tips on origin. Evidence: `pushBatch` `default` branch, diff lines 411-413; the existing rejection tests reach only the single-refspec branch, diff lines 391-393.
- **MEDIUM**, class `design`, location `internal/gitrepo/pushround_integration_test.go:596-599`: no row pins the push of several that fails with no per-ref line (behaviour 4). If that break counted refs as landed, it would write tracking refs for pushes that never happened. The fix is a row whose remote URL is unreachable, or whose queued source does not resolve, asserting every `PushBranch` fails and no tracking ref moves. Evidence: diff lines 406-407 (`len(lines) == 0`) and the `!shown` landed case at diff line 408.

Tool calls (1):
- Grepped the test files for `--round-window` and `pushSpawnCommand` assertions and listed the gitrepo push test names, to learn which existing tests reach the multi-ref branches. My context had the diff, not the existing test inventory.

No throwaway repositories created.
