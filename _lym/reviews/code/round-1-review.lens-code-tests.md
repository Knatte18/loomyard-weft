```yaml
lens: code-tests
outcome: reported
```

Task: review this diff's tests under the code-tests lens.

**Each critical behaviour and the test that pins it**

1. `RenewLaunchedAccount` rewrites `account.json` only when the launched account fails its setting, or when told `always`. A letter, `auto`, `default`, an unregistered number and a blocked account are each covered. Pinned by `TestClaude_RenewLaunchedAccount` (`internal/shuttleengine/claudeengine/accountrenew_test.go`), which asserts the record afterwards through `wantRecord`.
2. A refused setting moves nothing. Pinned by the same test's row `ALetterWhoseNumberTheMachineDoesNotRegisterIsAnErrorThatMovesNothing`.
3. Beam-up relaunches a live orch whose check fails, with a resume and a watcher, whether its watcher is live or dead, and leaves a passing orch alone. Pinned by `TestStart_LiveOrchAccountCheck` (`internal/orchcli/accountrenew_test.go`), over a fake `renewAccount`.
4. The move verb renews with `always` and relaunches with a resume. Pinned by `TestMoveAccount` (`internal/orchcli/accountrenew_test.go`). It drives `moveAccount()` only, not `awaitExit` or the cobra verb.
5. Nothing pins the state left when the record has moved but the relaunch fails. In `renewOrchAccount`, `account.json` is already rewritten when `LoadState` or `relaunchStrand` fails (`start.go:755-762`). The orch then runs on its old account while the record names the new one, and the next check passes. No test injects that failure.
6. Nothing pins which session the renewal resumes. `TestStart_LiveOrchAccountCheck` seeds a state with no `SessionID`, so it cannot tell `renewal.SessionID` from the session the watcher recorded after a clear cycle (`accountrenew_test.go:105`). This is a coverage gap on run state; the correctness defect behind it belongs to the code-correctness lens.
7. `Runner.RenewAccount` (`session.go:261-280`) and the wiring `c.renewAccount = c.runner.RenewAccount` (`cli.go:209`) have no test. Every orchcli test replaces them with the fake.
8. `account set` in the prime writes `beam.account`, writes the tasks' earlier account into an unset `task_account`, writes none on a second set, and refuses an unregistered letter. Pinned by `TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount` (`placeaccount_integration_test.go`).
9. Nothing pins `account set` in a beam. `tasksAccountToKeep` with a beam slug, and its `chain.Places[0].Entry = false` override (`placeaccount.go:279-288`), are never run. A wrong chain there writes a wrong `task_account` that moves the tasks below.
10. Nothing pins that the detached child finishes the relaunch after the caller exits, as the D13 acceptance criterion asks at tier1. `StartAccountMove` returns early under `testing.Testing()` (`moveaccount.go:284`), and `awaitExit` has no test.
11. A beam below an `account set` place, relaunched at its next beam-up on B or left alone under `auto`, is covered only piecewise. The claudeengine rows cover the check and the orchcli fake covers the relaunch. No tier1 test combines them as the D12 and D13 criteria ask.
12. The run-session refusal lets an orch, a beam's orch included, past and still refuses a task run's session. Pinned by `SetLetsAnOrchPastTheSessionRefusal_*` and `SetRefusesASessionOfATaskRun` (`cli_test.go`).
13. `beam create` resolves the account before the run starts, and a failure refuses the create. Pinned by the `TestCreate` call order and the row `TestCreate_StepFailureNamesTheRerun/AccountResolveFailure`. `resolveBeamAccount` itself, with its `DropAccount` and the `Entry`/`Absent` override, has no test. That is not critical, so it is no finding.

The changed existing tests loosen nothing:
- `SetRefusesASessionOfATaskRun` changes its role from orch to darn. That follows the D13 behaviour change, and a task strand is still refused.
- The `create_test` `wantCalls` lists only gain the `account` step.
- `testmain_test.go` only adds the hermetic git environment.

I found no redundant or tautological new test. The expected values in the claudeengine table come from literals.

**Findings**

- **F-T1**
  - Severity: MEDIUM. Class: design.
  - Location: `internal/orchcli/accountrenew_test.go#TestStart_LiveOrchAccountCheck`
  - Summary: no test covers a renewal that moved the run's `account.json` followed by a relaunch that fails. That failure leaves the orch on its old account while its record names the new one, so every later check passes.
  - Evidence: `internal/orchcli/start.go:755-762` and `internal/shuttleengine/claudeengine/accountrenew.go:56`.
- **F-T2**
  - Severity: MEDIUM. Class: design.
  - Location: `internal/orchcli/accountrenew_test.go#TestStart_LiveOrchAccountCheck`
  - Summary: no row seeds an orch state whose `SessionID` the watcher recorded after a clear cycle and differs from the run record's. Which session the relaunch resumes is therefore never pinned.
  - Evidence: `internal/orchcli/start.go:759`, `internal/orchengine/watcher.go:454-458` and `internal/shuttleengine/sessionread.go:132-139`.
- **F-T3**
  - Severity: MEDIUM. Class: design.
  - Location: `internal/orchcli/moveaccount.go#StartAccountMove`
  - Summary: the D13 tier1 criterion asks that the detached child complete the relaunch after the calling process exits. No test pins it: `StartAccountMove` does nothing under `go test`, and `awaitExit` and the `move-account` cobra verb have no test.
  - Evidence: `internal/orchcli/moveaccount.go:283-336`, and the summary's line "The detached spawn is a no-op under test".
- **F-T4**
  - Severity: MEDIUM. Class: design.
  - Location: `internal/claudecli/placeaccount_integration_test.go#TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount`
  - Summary: `account set` run in a beam has no test. A wrong `task_account` from `tasksAccountToKeep`'s beam chain, with its head override, would move every task below the beam onto another account.
  - Evidence: `internal/claudecli/placeaccount.go:279-292`.
- **F-T5**
  - Severity: LOW. Class: design.
  - Location: `internal/shuttleengine/session.go#RenewAccount`
  - Summary: no test drives `Runner.RenewAccount` or the orchcli wiring to it. The D12 tier1 criterion's end-to-end case, an alive orch on `default` relaunched with a resume through the real runner, is covered only by a tier0 engine test and a fake.
  - Evidence: `internal/shuttleengine/session.go:261-280` and `internal/orchcli/cli.go:209`.

Tool calls: none. No throwaway repository was created.
