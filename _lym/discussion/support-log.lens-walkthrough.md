```yaml
lens: walkthrough
outcome: reported
```

The record holds up end to end for D2, D3 and D8. D4/D5 and D6/D5 are broken: in each pair the keep-by-name rule blocks the fold. D7 breaks for two packages that have no `tier1` row.

**Decisions walked**
- **D1** (`cmd/lym` fold only, others cut): held on its own terms. How much it cuts depends on the D6 finding.
- **D2** (orchengine watcher trigger): held. The trigger choice sits inside `Watcher.tickIdle` in `watcher.go`, which is ratchet-listed at 1153 lines. Pulling it into a new file shrinks `watcher.go`, and D8 lowers the entry. The wait loop stays in `watchloop.go`, which `cmd/lym/daemonwakeups_test.go` lists.
- **D2** (farmserve own-user needs check): conflicts with D5, finding 3.
- **D3** (driftengine rig over `commitstore_test.go`): held, since the store is kept and no new stand-in is added.
- **D4/D5** (farmserve serve flow): broken, finding 1.
- **D6** (scanner and wiring folds): broken, finding 2.
- **D7** (whole-package `tier1` call over the six packages): broken for `internal/orchengine`, finding 4.
- **D8** (shrinking `internal/orchengine/watcher.go`): held. The ratchet entry is lowered, and no file named in `daemonwakeups_test.go` moves.

**Findings**

1. **MEDIUM — D4 and D5: the one farmserve serve flow cannot absorb three kept names.**
   - D4 folds `serve_test.go`, `connection_test.go` and `update_test.go` into one serve flow.
   - D5 keeps by name three tests in those files:
     - `TestRun`, in `serve_test.go`;
     - `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub`, in `connection_test.go`, which `pattern/PATTERN-gate-farm.md` cites;
     - `TestACallerOfAnotherBuildIsGrantedNoRun`, in `update_test.go`, which `pattern/PATTERN-lym-release.md` cites.
   - Walked through, either the fold stops at three tests or two cited names vanish and D5's acceptance fails.
   - The record should say which name the flow carries and that the other two stay as separate tests. Or it can let D8 move the citations to the flow's name.

2. **MEDIUM — D6 and D5: under keep-by-name, the `cmd/lym` folds delete almost nothing.**
   - The uncited list of `cmd/lym` tests from exploration holds only ten names, and none is a wiring test.
   - So every wiring test is cited somewhere: `main_test`, `clitree_test`, `exitcode_test`, `jsonhelp_test`, `shortcuts_test` and the pre-run tests, all `tier0`.
   - Most scanner self-tests (`tiersleep`, `gitkitspawn`, `tmuxkitspawn`, `treesitterlink`) are cited too.
   - D6's own clause, that a test a kept name covers stays, then blocks each fold. The end state is roughly ten tests removed, which misses the cut D6 promises.
   - That scan also searched all of `docs/`, research and benchmark reports included. D5 counts only `pattern/`, `PATTERN.md`, `contracts/` and `doc.go`. So the 103 figure overstates what D5 keeps, and the real keep set was never computed.

3. **LOW — D2 and D5: the own-user needs check is tested twice.**
   - D2 moves the check into a `tier0` table.
   - D5 keeps `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` (`ownuser_integration_linux_test.go`, `tier1`) by name.
   - The record does not say the kept test shrinks to wiring, one refusal through the real mode, so the rule ends up tested in both places, which D5's delete rule forbids.
   - The same applies to `TestServerLogsToItsRAMRoot` against D2's RAM-root choice.

4. **MEDIUM — D7: two packages produce no `tier1` figure.**
   - `internal/orchengine` has no `tier1` test file. `lym gate test` only targets packages that hold a test of the tier, so the `--no-carry` call starts no binary for it, and `package_costs` has no `tier1` row and no `latest` entry.
   - `cmd/lym` and the others have only `tier2` baselines today.
   - D7 and its acceptance criterion call `lymnet/farmserve` the one package without a figure. Walked through, orchengine also yields none, and the record does not say how to state it (as zero or as no `tier1` tests).

5. **LOW — D5: `TestRun` is cited for a different package.**
   - The writer's scan matched `TestRun` in `pattern/PATTERN-run-fsm.md` to farmserve's `serve_test.go`.
   - That background cites `TestRun` in `internal/runpusher` (line 41: "by `TestRun` in `internal/runpusher`").
   - Read literally, D5 keeps farmserve's `TestRun` by name for no reason, which feeds finding 1.

**Tool calls**
1. Grepped the files that hold the farmserve tests the docs cite, and the `TestRun` lines in `PATTERN-run-fsm.md`. My context had the doc-to-test mapping but not which file each test sits in.
2. Grepped the tiers of the `cmd/lym` wiring tests and the `tier1` file counts per package. My context lacked the wiring tiers and the orchengine `tier1` count by tier call.
3. Listed the functions in `internal/orchengine/watcher.go` and the watcher file sizes. My context lacked where the trigger rule lives and its size against the ratchet.
