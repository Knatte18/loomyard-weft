# Card 17 — reedcli-cli-lifecycle-flow

**Create:**
- `plan:internal/reedcli#TestCLILifecycle_RealTmux` -> `func TestCLILifecycle_RealTmux(t *testing.T)`

**Edit:**
- `tools/sandbox/SANDBOX-REED-SUITE.md`

**Delete:**
- `internal/reedcli#TestCommand_ColdHub`
- `internal/reedcli/naming_integration_test.go`
- `internal/reedcli/smoke_coldstart_test.go`
- `internal/reedcli/smoke_warmpath_test.go`
- `internal/reedcli/smoke_debuglog_test.go`
- `internal/reedcli/smoke_selvage_keepalive_test.go`
- `internal/reedcli/smoke_teardown_test.go`
- `internal/reedcli/smoke_lifecycle_test.go`
- `internal/reedcli/unlessname_integration_test.go`
- `internal/reedcli/smoke_proctree_test.go`

**Uses:**
- `internal/reedcli#newRigHub`
- `internal/reedcli#newRigHubAndServer`
- `internal/reedcli#coldAddLaunchCmd`
- `internal/reedcli#skipWithoutMultiplexer`
- `internal/reedcli#smokeReapLaunchCmd`

**After:**
- `14-reedcli-rig`
- `16-reedcli-recovery-flow`

**Intent:**
D6's tier2 CLI lifecycle flow, kept in `internal/reedcli/cli_integration_test.go`, the path `cmd/lym/cwdmutation_test.go` and `internal/webstercli/cli_tmux_test.go` cite.
`TestCLILifecycle_RealTmux` opens with `tiergate.Require(t, 2)` and `t.Parallel`, carries a doc comment listing its scenarios, and covers as named subtests:
cold hub refusals, the state file, up, add with the `--if-absent` reopen and a strand pane spawned at its told anchor, naming and list, status, `--unless-name`, attach,
remove detached, from inside a strand included, and foreground, the retiring field of status, debug-log prune, Selvage keep-alive,
a foreign pane that up reaps and add never adopts, its pid polled gone, the refusal of a worktree name tmux would rewrite, down and teardown.
It replaces `TestCommand_ColdHub`, `TestStrandNamingAndList`, `TestSmokeColdStart`, `TestSmokeAttach`, `TestSmokeDebugLog`, `TestSmokeSelvage`, `TestSmokeTeardown`
and `TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite`, and the rest of `TestSmokeSessionReconcile` after card 16 took its scrubbed-state subtest:
`ForeignPaneIsReapedByUpAndNeverAdoptedByAdd`, `IfAbsentReopenIsIdempotent`, `StrandPaneSpawnsAtToldAnchorNotProcessCwd` and `RemoveByNameDetachedFromInsideStrand`.
The `--unless-name` steps of `unlessname_integration_test.go` move in as subtests, with their helpers.

- The foreign-pane subtest boots its own worktree (D4), since it asserts the session's whole pane set and needs no strand tracked;
  its pid check stays here, as no reedengine test asserts the pid (D6).
- The rewrite refusal subtest boots a sibling worktree under a name tmux would rewrite and reads the socket's session list for two names only:
  no session under the rewritten name, and the prime worktree's session still there (D6); a critical past fault (D7).
- The down and teardown subtest runs down in one worktree on a hub and key of its own, from `newRigHubAndServer`,
  and asserts the sibling's session, pane subtree and backing server alive (D6); a critical past fault (D7).
- Every subtest drives reed through `clihelp.ExecuteIn` with the worktree as its argument,
  and calls neither `t.Chdir` nor a helper that changes the working directory (D6), so `cmd/lym/cwdmutation_test.go`'s entry and `//lym:watch` line stay true unchanged.
  `deferHubRelease` no longer changes it after card 14.
- No subtest sets process-global state, so the flow has no serial companion.

`tools/sandbox/SANDBOX-REED-SUITE.md` cites subtests this card deletes, as the headless coverage of its manual checks:
`TestSmokeTeardown`'s at lines 254, 275 and 388, `TestSmokeAttach/AttachRendersInsideHarnessPane` at 325,
and `TestSmokeSessionReconcile/ForeignPaneIsReapedByUpAndNeverAdoptedByAdd` at 363 and 364.
Each line is repointed to the `TestCLILifecycle_RealTmux` subtest that now holds that behaviour; line 344's `TestSmokeClaudeResumeRecallsCodeword` stays.

`smoke_proctree_test.go`, emptied by card 14, is deleted.
A helper only a deleted file used moves into `cli_integration_test.go` with its test, `runVerb`, `statusNames` and `listRows` included.
No deleted test carries `//testtiming:keep`.

**ImpactSummary:** test-only; eight tier2 reedcli files and one test fold into one tier2 flow in the file the cwd guard lists, and the sandbox suite's citations follow; no production code changes.

**Commit:** 17: reedcli: fold the CLI's tier2 lifecycle tests into one flow
