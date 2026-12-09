```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Each critical behaviour and the test that pins it:**

1. **A task session on `auto` passes over the orchs' account once it is past the reserve.** Pinned by `TestPrepare_SettlesTheRowAtLaunch/ATaskOnAutoPassesOverTheOrchsAccountPastItsReserve` (`internal/shuttleengine/claudeengine/accountrow_test.go:220-223`). Account A is the orchs', used 94 % and resetting in 1h, so it ranks first; B is at 90 %. The row expects B. This is the test the board entry asks for.
2. **An orch's own session is never held, and its row gets the `Orch` mark.** Pinned by `TestPrepare_SettlesTheRowAtLaunch/AnOrchOnAutoTakesItsAccountPastTheReserveAndMarksItsRow` (`accountrow_test.go:224-227`). It fails if the hold reached the prime or the mark were not written. The existing prime and beam rows now expect `Orch: true` (`accountrow_test.go:236-270`), which tightens them.
3. **The run-start reservation holds the reserve and falls back when no other account admits.** Pinned by `TestClaude_ReserveAccount/TheOrchsAccountPastItsReserveIsReservedOnlyWhenNoOtherAccountAdmits` (`accountreserve_test.go:91-120`). The first row expects account 2; the second row refuses B by its five-hour use of 97 against the 95 target and expects account 1. The launch-room wait runs the same `admitAndReserve` (`launchroom.go:101`), so this test covers it too.
4. **Other worktrees' rows, the orch row among them, survive a task's launch.** Pinned by the new `others` field of `TestPrepare_SettlesTheRowAtLaunch`. It is copied into `wantRows` and checked with `reflect.DeepEqual` on the rows read back (`accountrow_test.go:258-283`).
5. **An out-of-range `claude.pacing.orch_reserve` is refused, and the template default of 85 loads.** Pinned by the new `pacingRows` row (`config_test.go:256`) and the `OrchReserve: 85` expectation (`config_test.go:82`).
6. **`ShowAccounts` names the reserve under the orchs' account, and its next pick in a task worktree holds the reserve.** Pinned by `TestClaude_ShowAccounts/TheOrchsAccountNamesItsReserveAndATaskSessionPassesItOver` (`accountverbs_test.go:432-462`).
7. **The usage-limit switch holds the reserve and keeps the `Orch` mark when it rewrites the row.** No test pins either. Neither counts as critical under the lens: a break leaves an account unreserved until the worktree's next fresh launch, and loses no data and corrupts no record. Not a finding.

**Findings:** none.

Narrow tests: none I could fold into another test. Each new case drives its own public path:
- the launch pick through `Prepare`;
- the reservation through `ReserveAccount`;
- the reserve line and pick wiring through `ShowAccounts`;
- the setting through `LoadConfig`.

Each sits as a row or subtest of the existing broad test for its path. None duplicates another, and none removes or loosens an existing assertion.

I made no tool calls and created no throwaway repositories.
