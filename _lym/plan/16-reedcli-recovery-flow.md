# Card 16 — reedcli-recovery-flow

**Create:**
- `internal/reedcli/recovery_integration_test.go`
- `plan:internal/reedcli#TestRecovery_RealTmux` -> `func TestRecovery_RealTmux(t *testing.T)`

**Edit:**
- `internal/reedcli#TestSmokeSessionReconcile`

**Delete:**
- `internal/reedcli/smoke_staterecovery_test.go`
- `internal/reedcli#TestSmokeCrashRecovery`

**Uses:**
- `internal/reedcli#newRigHub`
- `internal/reedcli#newRigHubAndServer`
- `internal/reedcli#smokeReapLaunchCmd`
- `internal/reedcli#socketAndSessionIn`
- `internal/reedcli#envelopeError`

**After:**
- `14-reedcli-rig`

**Intent:**
D6's recovery flow in the new file `internal/reedcli/recovery_integration_test.go`, which is tier2 and apart from `cli_integration_test.go`.
`TestRecovery_RealTmux` opens with `tiergate.Require(t, 2)` and `t.Parallel`, and runs four named parallel subtests:

- A stale state file whose strand the CLI restores, from `TestSmokeStaleStateFile`.
- An orphan session, on a hub and key of its own (D4), from `TestSmokeOrphanSession`, its steps in order:
  remove never kills a sibling worktree's panes; the refused resume names the orphan and leaves no second session on the server;
  down names the session it abandons without killing it; the named remedy clears the refusal.
  These hold three critical past faults (D7): a remove from a copied `reed.json`, a refused resume, and down abandoning a live recorded session.
- Up after `reed.json` is removed while the session is up, on a worktree of its own (D4), from `TestSmokeSessionReconcile`'s `UpSurvivesAScrubbedStateFileWhileTheSessionIsUp`:
  Selvage is rebuilt under a new pane id, the record-bound strand panes stay alive and the next add succeeds; a critical past fault (D7).
  That subtest leaves `TestSmokeSessionReconcile` here; card 17 deletes the rest of it.
- Resume after the server is killed, `TestSmokeCrashRecovery`'s claim, which needs no LLM:
  the up after the kill clears the strand's stale binding, and resume rebuilds the strand live.
  It registers the hub key after reed's first up (D4), drives reed through `clihelp.ExecuteIn` in place of `t.Chdir`,
  and launches its strand with `smokeReapLaunchCmd` in place of the hard-coded `pwsh` line (D6).
  `TestSmokeCrashRecovery` is deleted; `TestSmokeClaudeResumeRecallsCodeword` stays in `smoke_resume_test.go` at tier3 (D6).

Every subtest drives reed through `clihelp.ExecuteIn` with its worktree, so none changes the working directory.
No subtest sets process-global state.
A helper only `smoke_staterecovery_test.go` used moves into the new file with its test.
No deleted test carries `//testtiming:keep`.

**ImpactSummary:** test-only; one tier2 file, one tier3 test and one tier2 subtest of reedcli fold into one tier2 recovery flow, no production code changes.

**Commit:** 16: reedcli: fold state, orphan and crash recovery into one tier2 flow
