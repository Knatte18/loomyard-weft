```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked the record's decision pairs, acceptance criteria and constraints against each other, using the code in context plus three reads.

**Pairs checked**
- D2 × D5, call-sequence pin for the shell-window fix. Held: `TestEnsureShellWindow` (`windoworder_test.go:170`) drives `OpenWindow` and `AttachArgv` and asserts `rename-window`, `move-window` and `set-option`, all from answers it already scripts.
- D2 × D5 × Constraints (no new answers), strand-window target. Broken: see F-A.
- D2 × D5, dead-holder reclaim. Held for placement: family 1 lists name reclaim. The tier0 reach gap is already in Open risks.
- D2 × D5, generation classification. Broken in mapping: see F-E.
- D2 × D5, `shellOptionArgvs` and `statusFormatPinArgvs`. Held: `TestPinGeometryOptionsLocked` (`windowsize_test.go:49`), `bar_test.go` and `bindingsplan_oplock_test.go` reach them at tier0.
- D2 × Acceptance on tmuxrec. Broken wording: see F-F.
- D4 × D5, server sharing for family 3 (attach, bar, bindings, mouse, tmux.conf). Held: each attaching or option-setting subtest takes its own key.
- D4 × D5, family 4's generation and pane-listing tests on the shared server. Held: they name their own sessions (`generation_integration_test.go:31`, `serverpanes_integration_test.go:122`).
- D4 (register after first boot) × D4 (hub-and-server start before boot) × D6 (debug-log prune, crash recovery). Held: `KillOnCleanup`'s `start-server` on a running server is the route `PATTERN-test-isolation` documents.
- D4 (rig holds the tmux start) × Constraints (a support file a tier1 test calls registers no tmux key) × tier-purity guard. Held: the guard skips support files (`tierpurity_test.go` header), and the acceptance bullet pins the tier1 flow to the hub start.
- D5 (process-global into a serial test) × the ensure-session test's `t.Setenv(scrubProbeEnv)` and logger capture. Held: D5's rule is generic and names the ensure-session test.
- D5 (family tests parallel) × the tier0 per-verb-family test absorbing `TestEnsureShellWindow`, which captures the process-global logger. Broken: see F-G.
- D5 × D7, sole-strand subtest with an add after the removal covering `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand`. Held.
- D5 (contract tests keep their names) × the sole-strand move. Held, given D5's stated claim about `doc.go`.
- D6 (every `cli_integration_test.go` subtest via `clihelp.ExecuteIn`) × D6 (CLI lifecycle covers attach and replaces `TestSmokeColdStart` and `TestSmokeAttach`). Broken: see F-B.
- D6 (no `os.Chdir` in the hub release helper) × the kept tier3 `TestSmokeClaudeResumeRecallsCodeword`'s `t.Chdir`. Held: `t.Chdir` is registered after `deferHubRelease` (`smoke_resume_test.go:207-209`), so its restore runs first.
- D6 serial list × the tier1 window flow's logger capture. Broken: see F-D.
- D6 Recovery × D7 critical × Acceptance (reedcli tests are only D6 flows), `TestSmokeOrphanSession`. Broken: see F-C.
- D6 × D7 critical, `TestSmokeTeardown`'s `DownInOneWorktreeLeavesSiblingSessionAlive`. Broken: see F-H.
- D6 × D7, `TestStatus_ReportsRetiringPerStrand` deleted for a flow assertion. Broken premise, low: see F-I.
- D6 refusal subtest (one name) × D7 critical rewrite fault. Held: the tier0 rows in `server_test.go:204-210` (dot, colon, backslash, tab) hold detection for each class, and the CLI subtest holds the stray-session check.
- D7 (helpers left unused are deleted) × D2 (sequence tests use `fakeTmux`). Held.
- D8 × D5 and D6. Held.

**Findings**

**F-A** — MEDIUM, consistency, `_lym/discussion/decision-record.md#D2`
- **Summary:** D2 pins the strand-window target only with "answers today's tier0 `fakeTmux` tests of the candidate's file already script". That file's one test scripts nothing and asserts no round trip. The marker-listing answer (`markerListVerb`) is scripted only in the tier2 `windowtarget_integration_test.go:130-135`. So the rule cannot be met for this candidate, and Open risks names only the generation classification and the reclaim.
- **Evidence:** `internal/reedengine/windowtarget_test.go:12-29`; `internal/reedengine/windowtarget.go:40-62`; `internal/reedengine/faketmux_test.go:27-41`.

**F-B** — BLOCKING, design, `_lym/discussion/decision-record.md#D6` (the changed sentence "Every subtest in `cli_integration_test.go` drives reed through `clihelp.ExecuteIn`…", and the matching Constraints bullet)
- **Summary:** The CLI lifecycle flow covers attach and replaces `TestSmokeColdStart` and `TestSmokeAttach`, but D6 also requires every subtest in that file to run in-process through `clihelp.ExecuteIn`. Reed's attach calls `syscall.Exec`, which replaces the test binary with tmux. That is why the current attach subtests run a built lym binary instead: through `lymbin.Run(exe, dir, …)`, or typed into a harness pane. Folded as written, the attach subtests cannot run.
- **Fix:** Allow a lym child process whose directory is set (`lymbin.Run`, or a harness pane) beside `ExecuteIn`, still with no `t.Chdir` or `os.Chdir`.
- **Evidence:** `internal/reedcli/attach_unix.go:32`; `internal/reedcli/smoke_coldstart_test.go:36-43,81-104`; `internal/reedcli/smoke_warmpath_test.go:160-176`.

**F-C** — MEDIUM, design, `_lym/discussion/decision-record.md#D6` (Recovery)
- **Summary:** Recovery takes only the sibling-pane remove case from `TestSmokeOrphanSession`. Its other three subtests get no destination in D6 and no deletion in D7:
  - `DiagnosticVerbsNameTheOrphanSessionRatherThanPointingAtResume`: a resume refusal that must leave no second session on the shared server.
  - `DownReportsTheSessionItAbandons`: guards a down that deletes `reed.json` while the recorded session keeps running.
  - `TheNamedRemedyClearsTheRefusal`.

  The acceptance criteria still say reedcli's tests are only the D6 flows. The first two meet D7's critical definition (a lost record, or corrupted run state on another session) and are missing from D7's list.
- **Evidence:** `internal/reedcli/smoke_staterecovery_test.go:197`; subtest comments at about lines 243-318 of the same file.

**F-D** — MEDIUM, design, `_lym/discussion/decision-record.md#D6` (serial process-global list)
- **Summary:** D6's list of process-global state to keep serial names the env vars and the pause gate but not the logger capture in `placewindowchild_integration_test.go:128`. `logcapture.Capture` repoints the process-wide logger output and restores it in cleanup. Folded into the parallel tier1 window flow, it would capture or reset sibling subtests' logging.
- **Evidence:** `internal/reedcli/placewindowchild_integration_test.go:128`; `internal/testkit/logcapture/logcapture.go:42-53`.

**F-E** — LOW, consistency, `_lym/discussion/decision-record.md#D2`
- **Summary:** D2 pins the generation classification with "family 4's test, over up's reads of the recorded session after a server rebirth". D5 puts "revival or resume after a server rebirth" in family 1 and "generation" in family 4. Neither section says whether the tier0 per-verb-family tests use the tier2 family numbering. The only tier0 answers that reach the classification drive `adoptPaneGenerationLocked` directly, not up.
- **Evidence:** `internal/reedengine/generation_test.go:137-186`; `internal/reedengine/generation.go:121-133,249`.

**F-F** — LOW, consistency, `_lym/discussion/decision-record.md#D2`
- **Summary:** D2 says the tmuxrec replays reach the "session start, stop, paste, status and pane-listing path, so they pin no extraction above". The acceptance criterion drops "pane-listing". The recordings also hold `rename-window` (the shell-window fix) and the marker `list-windows` calls, and the replay refuses any unrecorded call. So the replays do pin parts of the shell-window fix and window-target sequences, and D2's "pin no extraction" is false.
- **Evidence:** `internal/testkit/tmuxrec/testdata/*.json` (counts of `rename-window` and `list-windows`); `internal/testkit/tmuxrec/tmuxrec.go:399-430`.

**F-G** — LOW, design, `_lym/discussion/decision-record.md#D5`
- **Summary:** D5's serial rule for process-global state covers only the tier2 family tests. The tier0 per-verb-family test that absorbs `TestEnsureShellWindow` inherits that test's process-global logger capture, and D5 does not keep it serial.
- **Evidence:** `internal/reedengine/windoworder_test.go:165-170,214`.

**F-H** — MEDIUM, consistency, `_lym/discussion/decision-record.md#D7`
- **Summary:** D7 reads run state to include killing another worktree's session, yet its critical list leaves out `DownInOneWorktreeLeavesSiblingSessionAlive`. D6 replaces `TestSmokeTeardown` with only "down and teardown" and does not say this subtest is kept. Neither section names a reedengine test that holds it. `TestDown_EndsTheServerOnlyWhenNoSessionRemainsAndWritesTheStop` is a candidate; I did not read its body.
- **Evidence:** `internal/reedcli/smoke_teardown_test.go:125-160` (the subtest at about line 133); `internal/reedengine/lifecycle_integration_test.go:174-179`.

**F-I** — LOW, consistency, `_lym/discussion/decision-record.md#D7`
- **Summary:** D7 deletes `TestStatus_ReportsRetiringPerStrand` because "D6's CLI lifecycle flow asserts" the retiring key. No reedcli tier2 test asserts `retiring` today: a grep of every reedcli test outside `removedetach_test.go` finds none. In a real detached remove, retiring is true only between the mark and the child's removal, so the flow can reliably see only the false case. The deleted test pins true and false per strand. The case is not critical, so this concerns only whether D7's stated cover holds.
- **Evidence:** `internal/reedcli/removedetach_test.go:183-213`.

No throwaway repository created.

**Tool calls**
1. `smoke_coldstart_test.go:36-105` and `smoke_warmpath_test.go:160-204`: how the folded attach subtests drive reed; the context held only their names.
2. A grep for `syscall.Exec` in reed, the rewrite rows in `contract_integration_test.go` and `server_test.go`, and the `cmd/lym` tmux guards: whether attach replaces the process and which rewrite classes tier0 covers; not in context.
3. `tierpurity_test.go` header: whether the tier-purity guard scans rig support files; not in context.
