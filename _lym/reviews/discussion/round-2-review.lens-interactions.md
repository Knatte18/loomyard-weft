```yaml
lens: interactions
outcome: reported
```

Task: interactions lens over the decision record's pairs of decisions, plus each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D3 skip rows × D5 boardengine writer flows (concurrent-writer, push and replay): broken (F-A, F-B).
- D3 skip rows × D6/D8 map, "a holder that reaches the same branch": broken (F-A).
- D4 external-package flows × D5 boardengine merge of the internal-package tier1 tests: held. The merged tests use `holdSetterBeforePushHooks`, `statusText`, `boardWriteCommitMessage`, `renderManifestFile`, `swapLockSuffix` and `writeLockFile`, which `export_test.go` can re-export without the exported-API change D2 forbids.
- D4 one rig × D5 creelcli shared hub and daemon: broken (F-C).
- D4 "rig holds no hub builder" × D7 "each hub step a site of its own": held. The cap is set after the cut.
- D5 boardtest merge × D7 "no cap on boardtest": held. `boardtest/sync_test.go` holds the only site, and the git that `bench_cli_test.go` runs is not counted.
- D5 kept boardcli tests × D7 boardcli cap floor: held. `TestBoardOpen…`, `TestListedAccountCells` and `TestTriageStart` keep 5 sites, at least 1.
- D4 kept smoke helpers × D7 creelcli cap: held, since `newSmokeHub` keeps a `hubforge` site.
- D7 bound × D8 figure: broken (F-D).
- D6 bound × D8 map granularity: held.
- D2 refusal rows × D6 wording-pin deletion: held.
- D1 tables in internal test files × D4 flows in external files: held. creelcli is all internal, and D4 states that exception.
- D3 creelengine `verbs.go` move × Scope ratchet × the file-length Constraint: held.
- D3 new wait file × Scope `unboundedWaitFiles` line: held.
- D3 creelengine tenting move × D6 deletions × D9 holder names: held, since D9 makes each named tenting test keep its name or have its background line repointed.
- D5 broker smoke × D6 × D9: held.
- D3 fold × D3 acceptance criterion: broken (F-E).
- Test-speed constraint "tier0 spawns nothing" × D5 tier0 verb-family tests over a temp-dir board: held. 166 tier0 tests do that today.
- Stand-ins constraint × D4 slackengine rig: held.

**Findings**

F-A — MEDIUM, consistency, `_lym/discussion/decision-record.md#D3` (internal/boardengine skip bullet)
- Summary: D3 says the skip cases pin `SetOwners`'s skip branch and `commitBoardWriteAndPush`'s. The BOARD_SKIP_PUSH case is a status write through `Board.SetStatusPushed`, so it pins `Board.writePushed`'s own `b.skipGit || b.skipPush` branch. With D6/D8 in force, a map that places that row in the concurrent-writer flow (owner, hold and registry writers, all on `commitBoardWriteAndPush` or `SetOwners`) meets the record's words and leaves `writePushed`'s skip branch with no holder.
- Fix: name `writePushed`'s branch, and tie the skip-push row to the push and replay flow.
- Evidence: `internal/boardengine/statuspushed_integration_test.go:211-228`, `internal/boardengine/board.go:461,487-489`, `internal/boardengine/holdwrite.go:89`, `internal/boardengine/registrysetter.go:160,177`.
- Severity note for the handler: the D3 bullet is a changed hunk, but this is below BLOCKING.

F-B — LOW, design, `_lym/discussion/decision-record.md#D3` and `#D5` (boardengine flows)
- Summary: D3 makes the `t.Setenv` skip cases rows of D5's writer flows that "run serially". Those flows today run under `t.Parallel`, as `TestBoard_SetStatusPushed` and `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` do. A `t.Setenv` row panics under a parallel ancestor, so the flow's top level must stay serial. The record leaves that unstated, so the two decisions conflict unless the plan works out the constraint itself.
- Evidence: `internal/boardengine/statuspushed_integration_test.go:64-65,104-105,180-186`.

F-C — MEDIUM, design, `_lym/discussion/decision-record.md#D5` (internal/creelcli) against D4's one rig
- Summary: D5 lets the pair-scoped steps share one hub and its daemon on the strength of `CreelGeometry` alone. With D4's one rig, the daemon also carries per-rig state that is not derived from the hub path: the fake delivery, the daemon clock, `parentLive` and the bridge are fixed at `startDaemon`, and the client seam is reset per rig. Steps set `SetTurn`/`SetStrands`, count waits with `AwaitWaitsWhere`, and set `parentLive` before start, and each assumes its own instance. Steps also assert literal journal ids (`hookLine(1, …)`, `log --id 1`), and the ids come from the journal-wide `maxID` sequence, which separate pair slugs do not reset. The no-daemon steps cannot run beside a shared live daemon.
- Evidence: `internal/creelcli/cli_test.go:313-327,361-385,411-441,744-753,1449-1455,1481-1491,1493-1527,821-841`, `internal/creelengine/fold.go:297-319`.

F-D — LOW, design, `_lym/discussion/decision-record.md#D7` (Bound) against D8
- Summary: D7 hands the paths its cap does not see to "D8's tier1 git-call figure". D8's figure is a one-time before/after reading in this change's description, so it bounds no later change, which is the regrowth D7 exists to stop according to its own Rationale. Only the cost baseline remains as a standing bound. The tier2 broker smoke's git, run through the built binary, is in neither the cap nor D8's tier1 figure.
- Evidence: decision-record D7 Bound and Rationale, D8 bullets; `internal/creelcli/smoke_broker_test.go:146,669`.

F-E — LOW, consistency, `_lym/discussion/decision-record.md#Acceptance criteria` (D3 bullet) against D3
- Summary: D3 says a fold's table gains rows, or a pure function with no table gains one, naming `loopWait` and `operatorMentions.due`. The D3 criterion also accepts "D8's map records it as folded, with the reason", so a fold can pass with no rows. The criterion is looser than the decision.
- Evidence: decision-record D3 fold sentence (line 63), slackengine fold bullet (line 90), D3 criterion (line 241).

Tool calls: none. Everything was already in the inherited context. No throwaway repository was created.
