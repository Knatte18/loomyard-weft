```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

1. A bring-up in the orch's own pane makes no inline renewal and starts one detached check, so it never removes its own strand. Pinned by `TestStart_LiveOrchAccountCheck`, by its rows `ABringUpInTheOrchsOwnPaneHandsTheCheckToADetachedMove` and `...WithADeadWatcherHandsTheCheckToADetachedMove` (`internal/orchcli/accountrenew_test.go:98-105`). They assert no renewal call, one detached check, no starts and no removals.
2. A bring-up outside the pane keeps the inline check and relaunch. Pinned by the existing rows of the same test, where `inPane` is false and the fake `callerInPane` returns false (`accountrenew_test.go:93-97, 106-109, 120`).
3. The bring-up passes the strand's own `PanePID` to the pane check. Pinned because the fake answers true only for `panePID == 4242` (`accountrenew_test.go:115, 120`).
4. `moveAccount(false)` renews with `always=false`. Pinned by the `TestMoveAccount` row `AMoveOnAFailedCheckRenewsOnlyAnAccountThatFailsTheCheck` (`accountrenew_test.go:180-184`).
5. The detached move survives the strand removal that ends the pane and leaves a running orch. This is the defect the diff fixes, and it broke before. **No test pins it.** The unit rows replace `startAccountCheck` with a counter (`accountrenew_test.go:122`), and `startAccountMove` is a no-op under `go test` (`moveaccount.go:55-57`). `TestMoveAccountVerb_RelaunchesOnlyOnceTheStartingProcessHasExited` (`moveaccount_integration_test.go:29`) drives the verb without `--on-failed-check` and without a starter inside a pane that gets removed.
6. `--on-failed-check` is passed from `startAccountMove` through cobra to `moveAccount(!onFailedCheck)`. No test, but a missing test for a single flag is no finding.

**Findings**

- **MEDIUM**, class `design`, at `internal/orchcli/accountrenew_test.go:98-105`. No test would fail if a bring-up started from inside the orch's pane again left no orch running. The new rows check only that the bring-up hands off the check. Nothing drives a detached move, started from a process below the strand's pane, through the strand removal to a running orch. A tmux-tier test in `internal/orchcli` could pin this: start a bring-up inside the orch strand's pane, let the account check fail, and assert a live orch strand plus a watcher afterwards. Evidence: `accountrenew_test.go:122` (a counter stands in for the detached start), `moveaccount.go:55-57` (the start does nothing under test), `moveaccount_integration_test.go:29` (no `--on-failed-check`, no pane).

**Test economy:** the new cases are rows in the two existing table tests, with no new top-level test. The expected values are literals (`want = nil`, a count of 1, the warning substring), so nothing is tautological. The renewals assertion changed only to expect no call on the new in-pane rows, and every existing row is checked as tightly as before.

**Tool calls**
- One grep of `internal/orchcli/moveaccount_integration_test.go` for its test names and flags. My context had only its filename, and I needed to know whether it covers the detached path or `--on-failed-check`.

No throwaway repositories were created.
