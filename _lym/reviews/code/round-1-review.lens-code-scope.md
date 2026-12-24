```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions (lens code-scope). Three LOW findings; no change lacks a decision, and every decision has a change that builds it.

**Changes to decisions**

| Change | Traces to |
|---|---|
| `lymnet/peerservice` `farmconn.go`, `farmkeep.go`, and the edits to `exchange.go`, `link.go`, `discovery.go`, `hubfacts.go`, `sshlink.go`: farm connections between peer services, in both directions, on tailnet and SSH, with the token over the link | D6, D5 part, D3 part |
| `farmwire`: request and data frames; `Pairing` loses its candidates, install directory and checksum | D6 |
| `farmlisten`: unix socket only; bootstrap and forward code deleted | D6 |
| `farmserve` `farmsocket.go`, `servedhub.go`, `connector_*.go`, and the rework of `serve.go`, `connection.go`, `entry.go`; dial, handoff and link code deleted | D6 (socket taken only from the peer service's user, exported interface) |
| `farmserve` `pairings.go` deleted; `prune.go` removes stored pairings | D6 |
| `farmserve/peerservice.go`, `cmd/lym/hubfacts.go`: wiring, and naming only enabled hubs | D6 and its Exports |
| `farmserve` `probe.go`, `units.go`, `unitstarts.go` and their tests | D13 |
| `peerengine`: port claims, parked and revoked ports, `Boot`, `SSHOnly` and the forward grants on key lines removed | D6 (pinned ports go) |
| `farmcore`: listener facts, drain causes and peer choice follow the hub's token instead of a listen address | Forced by D6 |
| `gatecli`: `farmlink.go`, the start over a forward and `--listen` removed; pair and listener lifecycle reworked. `peercli`: `link` serves `peer` alone | D6, or forced by it |
| `gateslot`, `lymdirs`, `netdirs`: names and readers removed; both keys kept in the template | Goal's sentence on `gate.farm.listen` and `gate.farm.transport` |
| Drain removed from the server update (`update.go`, `updaterules.go`, `scheduler.go`) | Forced by D6: the drain guarded the dialled and held connections that go |
| `farmkit`, `lymbin`, `farmstart`, `farmlive`, `hubview`, `farmcaller` tests; `daemonwakeups_test.go`, `networkowner_test.go` | Forced |
| `cmd/lym/farmpeers_integration_linux_test.go` | D5/D6 acceptance criterion |
| `docs/gate-farm.md`, `docs/overview.md`, `PATTERN.md`, and pattern files gate-farm, network-module, peer-join | D13's passage, the declared PATTERN change, or forced |
| Traces to none | None found |

**Goal points to changes**

- **D6, whole:** built by the rows above. The removal of the reverse forward is incomplete in the root setup script (findings 1 and 2).
- **D3, encryption of each farm connection between peer services:** built. Farm connections open through the peer services' proven connection and are relayed over it.
- **D5, both directions over sessions the login side opens:** built by `requestFarm`, `takeFarmRequest` and `dialAsFarm`.
- **D13, whole, with docs:** built in code, tests and docs. The laptop run with `memory.swap.current` 0 has no evidence in the diff; `summary.md` says it was not run.
- **Farm user's server still started and updated by the sender's login, with no pairing handed over:** built. `TestFarmPair` checks that the start's stdin is empty.
- **The two keys lose their readers but stay in the template:** built. `LoadConfig` still validates both.
- **Exports, the interface and two sockets:** built.
- **`Added after Discussion`:** the record has no such entries.

**Findings**

1. **LOW, `scope`, `lymnet/peerengine/setup.go:187`.**
   - Summary: the sshd drop-in still sets `AllowTcpForwarding remote`, the server-side permission for the reverse forward that the Goal says goes.
   - Evidence: `setup.go:187`, and the Goal in `_lym/discussion/decision-record.md` ("the reverse forward with its pinned ports … go"). `setup.go` is not in the diff. `summary.md` names the leftover.
   - Limit on impact: key lines carry `restrict`, so no peer key gains a forward from it. The setting stands before the `Match` block, so it applies to every login on that sshd.
   - Fix: set it to `no`, with the script revision this needs. If the extra root step is unwanted now, name the part that will take it.

2. **LOW, `scope`, `lymnet/peerengine/setup.go:373` and `:379`.**
   - Summary: the setup script still records the `boot` id, whose only purpose was freeing parked ports, and the diff removed that reader.
   - Evidence: the diff of `lymnet/peerengine/setuprecord.go` deletes `Boot`, `readBoot` and `parkFreed`. My search found no other reader of the recorded value. `netdirs.BootIDFile` (`lymnet/netdirs/netdirs.go:115`) is now used only by this script line.
   - Fix: drop the script's boot lines, the constant and the `boot` value in `lymnet/peerengine/start_test.go:36`, in the same script revision as finding 1.

3. **LOW, `scope`, `pattern/PATTERN-lym-files.md:148` and `:151`.**
   - Summary: a rule document the change makes stale was not edited. It still describes the `PeerForwardsDirName` directory of forwarded-port claims and says the own-user server directory "also holds the stored pairings with their tokens".
   - Evidence: those two lines. `PeerForwardsDirName` no longer exists in any Go file, and the server now deletes stored pairings (`lymnet/farmserve/prune.go:21`).
   - Fix: delete the forwards sentence and the stored-pairings clause.
   - The code-affected-set lens may report this one too.

**Tool calls (6)**

1. The record's Goal and Scope sections: my context held only a paraphrase of the Goal.
2. `git diff --stat` with a path exclusion: failed on the pathspec and read nothing.
3. A search for names of the removed paths, and `PATTERN-lym-files.md` lines 140–156: context held only partial hits.
4. `git diff --numstat`: context lacked the per-file list needed to map every file to a change.
5. The record's Decisions through PATTERN changes, the sshd drop-in in `setup.go`, and a search for `forward` in the docs: needed the exact wording.
6. Readers of the recorded boot id, and the small hunks in `setuprecord.go`, `ramroot.go`, `route.go`, `farmthrottle.go` and `run.go`: needed to settle finding 2 and trace those hunks.

I created no throwaway repository and changed no file.
