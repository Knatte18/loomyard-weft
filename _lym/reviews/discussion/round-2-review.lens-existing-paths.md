```yaml
lens: existing-paths
outcome: reported
```

## existing-paths lens report

Paths traced, per decision:

- D5 creelcli shared hub, journal id sequence (`creelengine/fold.go:318`, `maxID++`) read by the steps' literal-id assertions (`cli_test.go:1003`, `:1016`, `:1050`, `:1238`, `:1301`, `:1353-1382`, `:1451-1454`, `:1523`, `:1538`): **breaks**.
- D5, the "no posted event" log checks at `cli_test.go:774`, `:797`, `:996`: **breaks** on a journal that earlier steps posted to.
- D5, the no-daemon steps at `cli_test.go:744-753` and `:1481-1491`, which need the hub's socket to have no daemon: **breaks** on a hub whose shared daemon is up.
- D5, journal records planted before the daemon starts (`cli_test.go:1232`, `carried`; `:1294-1295`, `inbound`): **breaks**. They are hub-level journal state, and D5 names only the malformed line.
- D5, daemon start-time options per rig: the fake `delivery`, the daemon `clock`, `bridge` and `parentLive`, set before `startDaemon` and passed into `creelengine.Options` (`cli_test.go:411-442`, `:858-859`). One shared daemon takes one set, and steps call `SetTurn`/`SetStrands` and count `AwaitWaitsWhere` waits on it: **breaks**.
- D5, process-global `seam`: `newRig` swaps it and restores it on cleanup (`:379-383`), and steps override `seam.registryDir` (`:598`) and `seam.live` (`:789`, `:803`, `:836`, `:880`). With one shared rig the restore runs only when the parent ends: **survives** only if each step restores its own override, and the record is silent on this.
- D5, `post --parent` steps add pair `b` twice through `hubforge.AddPairWith` (`:780`, `:823`) and hold the dobby lock (`:864-871`). Both are hub-level, and two adds of `b` collide on one hub: **breaks**.
- D3/D5, the skip rows' `BOARD_SKIP_GIT` read by `SetOwners` (`ownerset.go:190`): **survives**.
- D3/D5, `BOARD_SKIP_PUSH` read by `Board.writePushed` (`board.go:487`), the path `SetStatusPushed` takes: D3 names `commitBoardWriteAndPush` instead, which neither skip case reaches: **misread**.
- D3/D5, `ApplySkipEnv` also read by the hub-event recorder (`events.go:139`, `:148`) under a skip-git row: **survives**.
- D7, the `RequireFixtureBuilderCap` floor (`buildercalls.go:89`) against boardcli's kept sites (`accountlisting_integration_test.go`, `open_linux_integration_test.go`, `triagestart_integration_test.go`), against boardengine's flows and against creelcli: **survives**. boardtest gets no cap, and its only site is in `sync_test.go`: **survives**.
- D8, the `package_costs` latest row read once after each call: **survives** as stated.

## Findings

1. **BLOCKING, design, `_lym/discussion/decision-record.md#D5`**
   - Summary: D5 shares one hub and daemon among the pair-scoped `TestCreelCLI` steps because `CreelGeometry` derives the socket and journal from the hub path. Existing steps read daemon-wide state that pair slugs do not separate, so they fail on a shared daemon:
     - the journal's one id sequence: steps assert literal ids 1, 2 and 3 and "no posted event";
     - the daemon's start-time fake delivery, clock and `parentLive`;
     - the absence of a daemon;
     - journal records planted before the daemon starts;
     - pair `b` added twice.
   - D5 hands the search for the remaining hub-level steps to the plan ("The plan reads each subtest's setup..."), which is a deferred research question.
   - Evidence:
     - `internal/creelengine/fold.go:318`;
     - `internal/creelcli/cli_test.go:1003`, `:1016`, `:1353`, `:1451-1454`, `:1523` (literal ids);
     - `:774`, `:797`, `:996` (no posted event);
     - `:744-753`, `:1481-1491` (no daemon);
     - `:1232`, `:1294` (planted journal records);
     - `:411-442`, `:858` (daemon options);
     - `:780`, `:823` (pair `b`).

2. **MEDIUM, consistency, `_lym/discussion/decision-record.md#D3`**
   - Summary: D3 says the skip cases pin `SetOwners`'s branch and `commitBoardWriteAndPush`'s. The `BOARD_SKIP_PUSH` case is a `SetStatusPushed` write, and that write takes `Board.writePushed`'s own `b.skipGit || b.skipPush` branch. Neither skip case reaches `commitBoardWriteAndPush`. A row built on a hold or registry writer to match D3's citation would leave `writePushed`'s skip branch with no holder.
   - Evidence: `internal/boardengine/board.go:435-436`, `:487-490`; `internal/boardengine/statuspushed_integration_test.go:211-228`; `internal/boardengine/registrysetter.go:160`, `:177`; `internal/boardengine/holdwrite.go:89`.
   - Note for the handler: this round is incremental and raises new findings only at BLOCKING. This finding sits on the changed F6 hunk but below that bar.

Tool calls:
1. `cli_test.go:580-620` with greps for `seam` overrides and literal journal ids. My context lacked the hubs refusal rows' seam override and the full set of literal-id assertions.

I created no throwaway repository.
