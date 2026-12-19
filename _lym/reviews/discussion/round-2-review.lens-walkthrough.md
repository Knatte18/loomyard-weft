```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case and checked the end state against what the decision says it is for.

Decision list:
- D1, case `WriteHold`'s standing and repeat judgement (`internal/boardengine/holdwrite.go:66-80`) moved into an unexported function over `store.holds` and `store.machines`, with a tier0 table in an internal test file (holdwrite tests are already `package boardengine`). Purpose met.
- D2, case `refuseRunSettingsCaller` (`internal/boardcli/runsettings.go:189`) given facts in place of a `*boardengine.Board`; the words stay literal, and importers see no change to the exported API. Purpose met.
- D3, case the `SkipPushCommitsTheStatusOnly` subtest (`internal/boardengine/statuspushed_integration_test.go:211-228`) turned into a writer-flow row. Purpose not met, see W2 and W3.
- D4, case `internal/creelcli`'s "two rigs" replaced by one rig that leaves `smoke_helpers_test.go`'s helpers unchanged. Purpose not met, see W4.
- D5 (`internal/creelcli`), case the pair-scoped hook-wait, post `--parent` and no-daemon steps run in order on one shared hub and daemon. Purpose not met, see W1.
- D5 (`internal/boardengine`), case `TestSync_Scenario` plus `boardtest`'s `TestSync` merged into one engine sync flow, after which `boardtest` holds no hub test. Purpose met.
- D6, case deleting the `SkipGit` subtest once its row sits in a flow and D8's map names it under the owner-writer family. Purpose met.
- D7, case `internal/boardcli` after the cut: the builder sites left are `accountlisting_integration_test.go` (2), `open_linux_integration_test.go` (2) and `triagestart_integration_test.go` (1), all in tests D5 keeps. That stays at or above `RequireFloor`'s 1, and `boardtest` correctly gets no cap. Purpose met. The bound's walk is in W5.
- D8, case `lym gate test --tier 1 ./internal/creelengine`, a package with only tier0 tests. `package_costs` still has a tier 1 `latest` row (git_calls 0, host neve, measured 2026-12-19T15:31:38), so the measured-time tie still works. Purpose met.
- D9, case `TestIntakeClose` folded into the intake table flow: its line in `pattern/PATTERN-tent-exits.md:72` is repointed in the same change. Purpose met.

Findings:

W1 — BLOCKING, design, `_lym/discussion/decision-record.md#D5`
- Summary: D5's `internal/creelcli` split rests only on `hubgeom.CreelGeometry`. A shared daemon also shares per-daemon state, and the steps today assert on that state with literals, so steps run in order on one hub break. D5 then leaves finding them to the plan.
- Walk:
  - `startDaemon` builds each daemon from its own rig's `delivery`, `clock`, `bridge` and `parentLive` (`internal/creelcli/cli_test.go:411-441`). On one daemon, a step's `r.clock.AwaitWaitsWhere(1, isProbeWait)` (cli_test.go:1498) and `r.delivery.SetTurn` or `SetStrands` (1474, 1497) read and change the other steps' fakes.
  - Message ids come from one journal-wide counter, `maxID++` (`internal/creelengine/fold.go:318`). The second step on the hub therefore gets an id above 1. Hook-wait asserts `hookLine(1, …)` and `log --id 1` (cli_test.go:1452, 1455), and the superseded step expects ids 1 and 2 (1525).
  - The post `--parent` step asserts that no posted event appears in `creel log` after its refusal (cli_test.go:~797). A shared journal already holds earlier steps' posts.
  - Two steps each call `AddPairWith(t, r.hub, "b", …)` (cli_test.go:780, 823), which changes the hub's pairs. The run-relay step holds the hub's dobby lock (`TryAcquireWriteLock`, ~871). Both are hub-level state, not pair-scoped mail.
  - "A verb with no daemon" (cli_test.go:744) and "hook-wait with no daemon" (1481) need a hub whose socket has no daemon, which a shared daemon hub cannot be.
- End state: the D5 sentence "The plan reads each subtest's setup to find any other step that changes hub-level state" leaves these facts to Plan, and the shared-hub flow fails as written.
- Fix direction: in D5, name which steps get their own rig: the no-daemon steps, the steps that add pairs or hold the dobby lock, and any step that asserts literal ids or an empty log. Alternatively, have the shared steps assert ids relative to the journal's state before the step.

W2 — MEDIUM, consistency, `_lym/discussion/decision-record.md#D3`
- Summary: D3 says the skip rows pin the writers' branch "as in" `SetOwners` (`ownerset.go:190`) and `commitBoardWriteAndPush` (`registrysetter.go:177`). The skip-push case writes a status through `Board.SetStatusPushed` → `writePushed`, whose own skip branch is `internal/boardengine/board.go:487`. Neither case reaches `commitBoardWriteAndPush`.
- Walk: D5 puts these rows in "a concurrent-writer flow over the owner, hold and registry writers" or the push-and-replay flow. A skip-push row written as a hold or registry write follows D3's citation and reaches `commitBoardWriteAndPush`. Then `writePushed`'s skip branch, held today only by `statuspushed_integration_test.go:211-228`, has no holder.
- Fix direction: name `Board.writePushed`'s branch (board.go:487) as the one the skip-push row pins, and keep that row a `SetStatusPushed` call.

W3 — MEDIUM, design, `_lym/discussion/decision-record.md#D3`
- Summary: the skip rows are to be serial rows inside D5's writer flows, and the round-1 fixer says those flows run under `t.Parallel`.
- Walk: a row that calls `t.Setenv` under a top-level flow that called `t.Parallel` makes Go panic. The file already notes this: "Not parallel: each step sets the environment, which a parallel ancestor forbids" (`statuspushed_integration_test.go:183`).
- End state: either the host flow drops `t.Parallel` and the whole flow runs serially, or the rows panic. The record states neither.
- Fix direction: say that the host flow's top level is not parallel, or keep the skip rows in a serial top-level flow of their own.

W4 — MEDIUM, consistency, `_lym/discussion/decision-record.md#D4`
- Summary: D4 removes "the two `internal/creelcli` rigs" but does not name them. The builders in the package are `newRig`/`addHub` (cli_test.go:361, 390), `newSmokeHub` (`smoke_helpers_test.go:49`) and `newBrokerHub` (`smoke_broker_test.go:121`).
- Walk:
  - `newSmokeHub` is the helper D4 itself keeps unchanged for the tier3 `smoke_llm_test.go`.
  - `newBrokerHub` builds on `newSmokeHub` (`smoke_broker_test.go:158`). It is tier2 with a built binary and tmux, which does not fit an in-process tier1 rig.
  - Whichever pair is replaced, the rig the step receives does not match what D4 says it replaces.
- Fix direction: name the two rigs D4 removes and say whether the broker test's builder stays.

W5 — LOW, design, `_lym/discussion/decision-record.md#D7`
- Summary: D7's bound lists the git paths the cap does not see by naming instances, and misses some of them.
- Walk: it names `boardkit.InstallReplay`, three fabricengine calls and `TestCLI`'s raw `git init`. It misses:
  - `gitexec.RunGit` in `internal/boardengine/sync_integration_test.go:72, 131, 288`, which sits in the sync flow D5 keeps;
  - raw git in `internal/boardcli/verbs_test.go:684`;
  - the git run by binaries started through `lymbin` (`open_linux_integration_test.go:46, 90`, `smoke_broker_test.go:146`).

  D8's figure covers tier1 only and only within this change, so the tier2 broker smoke's git has no guard of its own beyond the cost baseline.
- Fix direction: state the bound as a class, meaning any git a test runs other than through a `hubforge` or `gitkit` call site, and name what bounds it per tier.

Tool calls:
1. `lym gate report` `package_costs` rows for `internal/boardcli`, `internal/creelengine` and `internal/slackengine`, to check D8's case of a package with only tier0 tests; the context did not have `package_costs` rows. I created no throwaway repository.
