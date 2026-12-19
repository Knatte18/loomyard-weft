```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision run on one concrete case, end state checked against the decision's own purpose.

**List — decision, case, purpose met**

- **D1**, case `planOwnWindowPlacement` staying in reedengine with the engine asking it: met.
- **D2**, case: the generation classification is extracted, and its call sequence is checked by AC 2's tmuxrec replay: **not met** (F1).
- **D3**, case: the tented refusal table, and `windowPlacementMode` as a table: met.
- **D4**, case: the reedcli tier1 window flow takes the hub start and registers no tmux key: met.
- **D5**, case: the server-config `t.Setenv("HOME")` subtest goes to the serial family test: met. Case `slacktoggle_integration_test.go` and `overlay_integration_test.go` being placed in a family: **not met** (F5).
- **D6 tier1**, case: the OOM-notice and placement subtests fold into one tier1 flow: **not met** (F3).
- **D6 recovery**, case `TestSmokeCrashRecovery` "folds in when it needs no LLM": **not met** (F4).
- **D7**, case: delete `TestRemoveDetach` as "rule cases reedengine tests": **not met** (F2).
- **D7**, case: delete `TestSmokeSessionReconcile` as "re-checks a lower package": **not met** (F6).
- **D7**, case: delete `TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite`: partly met (F7).
- **D8**, case: reedcli tier2 `processes` before figure: **not met** (F8). Case: render tier2 after figure from a single-package run: doubtful (F9).
- **Constraints**, case: guard paths `barpush_test.go` and `cli_integration_test.go` are kept: met.

**Findings**

F1 — BLOCKING, design, decision-record.md Acceptance criteria bullet 2 and D2.
- The tmuxrec replay named as proof that the tmux call sequences are unchanged reaches only StartSession/StopStrand (AddStrand, RemoveStrand), Status, ListServerPanes and PasteSubmit.
- No recorded scenario reaches the shell-window fix, `pruneWindowGroups`, the strand-window target, a server rebirth's generation classification or the dead-holder name reclaim.
- So the extractions D2 names have no check of unchanged sequences once D5 deletes the `_RealTmux` twins and the per-verb `fakeTmux` tests.
- Evidence: `internal/testkit/tmuxrec/scenarios_test.go:106-190`; testdata holds only `session-ends`, `session-not-started`, `session-paste` and `session-start-stop`.

F2 — BLOCKING, design, decision-record.md D7 bullet "the rule cases of `TestRemoveDetach` … which reedengine tests".
- The rows MarksRetiringBeforeSpawning, FailedSpawnClearsTheMark and FailedClearIsNamedInTheError pin reedcli's own order: MarkRetiring, then `c.spawnRemove`, then the clear on a failed spawn.
- That order lives in `internal/reedcli/remove.go:94-105`, and reedengine has no spawn.
- D6's tier2 "remove detached" flow cannot make the spawn fail, so deleting the rows leaves the clear-on-failure rule untested, against the Goal.
- Evidence: `internal/reedcli/removedetach_test.go:81-98`, `internal/reedcli/remove.go:94-105`.

F3 — MEDIUM, design, decision-record.md D6 tier1 bullet.
- One tier1 flow is to fold files that set process-global state:
  - the OOM test's `t.Setenv(agentname.StrandNameEnv)`;
  - TestPlaceWindowChild's `t.Setenv("PATH")` and `t.Setenv(pauserecord.RunProcessEnv)`;
  - TestEndPairProcesses' process-global `pauserecord.InstallGate`.
- It also folds `t.Parallel` files: entersession, placewindow, title.
- D5's serial-test rule covers only reedengine. A parallel tier1 flow holding a `t.Setenv` subtest panics, and a gate installed beside a parallel sibling misleads it.
- Evidence: `internal/reedcli/oomnotice_integration_test.go:85-88`, `internal/reedcli/placewindowchild_integration_test.go:323,350`, `internal/reedcli/endpairprocesses_integration_test.go:23-35`.

F4 — MEDIUM, design, decision-record.md D6 recovery "`TestSmokeCrashRecovery` folds in here when it needs no LLM".
- The fact can be read now: the test imports no llmkit call and needs no LLM.
- Its strand command is `pwsh -NoExit -Command Write-Host ready`, so it needs pwsh on the host.
- What it asserts (stale binding cleared after a kill, then resume rebuilds the strand) is the same as D6's own "resume after the server is killed" item.
- So the conditional is a deferred fact, and folded as written it leaves a duplicate.
- Evidence: `internal/reedcli/smoke_resume_test.go:88-190`, line 106.

F5 — MEDIUM, design, decision-record.md D5 families.
- reedengine tier2 files outside every named family have no placement: `slacktoggle_integration_test.go`, `overlay_integration_test.go` (`TestReapSessionPanes_RealTmux`, `TestReapSession_CallOrdering_RealTmux`), `panememory_integration_test.go`, `launchscript_integration_test.go`, `spawn_integration_test.go`, `namerepair_integration_test.go`, `endsession_integration_test.go`, `switch_integration_test.go` and `strandops_integration_test.go`.
- D5's own placement step therefore cannot run on them, and "Plan maps the full set" hands the mapping downstream.
- Evidence: the tier listing of `internal/reedengine/*_integration_test.go`.

F6 — BLOCKING, design, decision-record.md D7 bullet on `TestSmokeSessionReconcile`.
- Its subtest UpSurvivesAScrubbedStateFileWhileTheSessionIsUp pins a past wedge: a deleted `reed.json` made up and resume fail on every later call.
- No reedengine test removes the state file under a live session. The only state removals in engine tests are `lock_test.go:231,255` and `server_test.go:444`, which are lock and cwd cases.
- D6's "stale state file" item is `TestSmokeStaleStateFile`, a different case.
- The other subtests are also reedcli-seam proofs: ForeignPaneIsReapedByUpAndNeverAdoptedByAdd, an adoption bug, and StrandPaneSpawnsAtToldAnchorNotProcessCwd, through `ExecuteIn`.
- Deleting the whole test as "re-checks a lower package" loses at least the wedge fault.
- Evidence: `internal/reedcli/smoke_lifecycle_test.go:127-181`.

F7 — MEDIUM, design, decision-record.md D7 bullet on `TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite`.
- The engine covers the refusal error only: `server_test.go:493` row RefusesARewrittenSessionName.
- The test's load-bearing assertions are that no session is created under the rewritten name and that the prime session survives.
- That is a fault that corrupts another worktree's session, which D7's own critical definition covers, yet D7's critical list omits it.
- Evidence: `internal/reedcli/smoke_lifecycle_test.go:297-383`, `internal/reedengine/server_test.go:480-500`.

F8 — LOW, design, decision-record.md D8 before table.
- `latest` moves with every run, of any tree, on any host.
- reedcli tier2 `processes` reads 1035 now (septim, 15:29), against the record's 1036.
- The before figures name no measured timestamp or host, and are not tied to the merge base, so they cannot be re-read.
- Evidence: `lym gate report` `package_costs` row for internal/reedcli tier2.

F9 — LOW, design, decision-record.md D8 "one uncached run of each tier per package".
- render holds only tier0 tests, and `lym gate test` fills targets only with packages holding a test of the tier.
- A single-package `--tier 1` or `--tier 2` run of render may then start no binary and print no cost line.
- In that case `latest.measured` never falls inside that run's `tier_runs`, and the stated proof fails for render.
- Evidence: `pattern/PATTERN-test-speed.md:43-46`; render's `tiergate.Require` count is 2 × tier0.

No throwaway repository created.

Tool calls:
1. grep for spawnRemove/MarkRetiring owners, engine state-file removals and global state in the tier1 files: the manifest lacked who owns the retiring-mark order, whether reedengine covers a lost `reed.json`, and which tier1 files set process-global state.
2. grep of the tmuxrec scenario steps and the reed verbs shuttle calls: the manifest lacked which reed verbs each recorded scenario reaches.
