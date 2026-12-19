# Card 15 — reedcli-window-flow

**Create:**
- `internal/reedcli/windowflow_integration_test.go`
- `plan:internal/reedcli#TestWindowVerbs_OnAHub` -> `func TestWindowVerbs_OnAHub(t *testing.T)`
- `plan:internal/reedcli#TestWindowVerbsSerial_OnAHub` -> `func TestWindowVerbsSerial_OnAHub(t *testing.T)`

**Delete:**
- `internal/reedcli/terminalwindowtitle_integration_test.go`
- `internal/reedcli/handterminalwindow_integration_test.go`
- `internal/reedcli/placewindowchild_integration_test.go`
- `internal/reedcli/placewindow_integration_test.go`
- `internal/reedcli/entersession_integration_test.go`
- `internal/reedcli/endpairprocesses_integration_test.go`
- `internal/reedcli/oomnotice_integration_test.go`

**Uses:**
- `internal/reedcli#newRigHub`
- `internal/reedcli#stopWatchedSession`

**After:**
- `12-reedcli-window-decisions`
- `14-reedcli-rig`

**Intent:**
D6's tier1 window flow in the new file `internal/reedcli/windowflow_integration_test.go`, which is tier1.
It replaces the window, placement, title, hand-terminal, enter-session, end-pair-processes and OOM integration files.
`TestWindowVerbs_OnAHub` opens with `tiergate.Require(t, 1)` and `t.Parallel`, takes a hub from `newRigHub` only,
and drives end to end, as named parallel subtests:
the `window` verb run through `clihelp.ExecuteIn` on the hub's worktree, with the `reedCLI` seams `lymBinary`, `openTerminal`, `handPlacement` and `placeWindow` stubbed as `window_test.go` stubs them,
asserting the envelope's `dir` and `title`;
the terminal window title of the prime's worktree, `ORCH [<shortname>:P0] root`, and of a task's worktree, each against its literal; a directory in no hub handed nothing,
the placement request and retile mode read from a real hub, the retile verb's refusal outside a hub, the machine's window command,
and enter-session driving the told tmux.
It asserts what the CLI wires, its envelopes and the files it leaves; the decision cases are card 12's rows, so the flow keeps one row of each wiring, not every case.
`TestWindowVerbsSerial_OnAHub` calls no `t.Parallel` and names in its doc comment the process-global state its subtests set (D6):
`t.Setenv` of `agentname.StrandNameEnv` (the OOM notice to the parent orch's creel mailbox),
`t.Setenv` of `PATH` and `pauserecord.RunProcessEnv` (the place-window child),
`pauserecord.InstallGate` (end-pair-processes),
and the process-wide logger and the durable log sink `logcapture.Capture` and `logger.SetDurableSinkDir` repoint (the arm-window verb).
The file references no `tmuxkit` export, so the tier-purity guard admits it at tier1.
A subtest taken from a file never built on Windows skips there, read from `runtime.GOOS`.
A helper only a deleted file used moves into the new file with its test, `eventually`, `settled` and `fileExists` included.
No deleted test carries `//testtiming:keep`.

**ImpactSummary:** test-only; seven tier1 files of reedcli fold into one tier1 flow with one serial companion, no production code changes.

**Commit:** 15: reedcli: fold the tier1 window tests into one window flow
