```yaml
lens: affected-set
outcome: reported
```

Task: the affected-set lens. For each card's change I looked for everything that reads or asserts it, and for the cards that cover it.

## List: change, set found, covering cards

| Change | Set found | Covered by |
|---|---|---|
| 1: `ForwardReadyLine` moves | `hub.runForward`, the `Forward` doc, `farmForwardCommand`, `TestRunKeepsItsForwardSession`, `TestFarmForwardCommand` | 1, whole |
| 2: record fields, revoke freeing | `ReadRecord` callers, `list.go` revoked row, `TestPolicyFileFollowsEveryChange`, `TestPeerVerbs`, farmkit's record writers (they set no `Dirs.Lym`, so no script) | 2, whole |
| 3: package probe, key texts | `runFarmPair`, `answeringSSH`, `TestFarmPair`, `TestLackingPackages`; no test asserts `sshRefusal`'s old text | 3, whole |
| 4: start script and fetch go | gatecli, farmlisten, farmserve, farmwire, lymdirs, the kits, docs, pattern; also `internal/gateslot` key texts and one leaser test | 4, in part: findings 3 and 4 |
| 5: setup script without sshd, record without keys | `farmmachine.go`, `farm_test.go`, `farmthrottle_test.go`, `sshHome` and `sshPairing`, viewcli `pairFarmMachine`, `probeNotRoot`, docs | 5, whole |
| 6: state per peer, `LeaseRequest.Peer`, protocol 16 | farmlisten internals, the leaser, start, status, `TestDecodePairing`; first-peer readers in `farmattempt.go:256`, `farmthrottle.go:396` and `hubview` stay right, since the chosen peer is first; no test holds the literal 15 | 6, whole |
| 7: pinned port, `Forwards`, `farmCandidates` | `farm.go`, `farmssh.go`, their tests, docs; the `gate.farm.transport` text stays true | 7; see finding 5 |
| 8: live and own-user peers | `ChoosePeer` callers, drain, replace, listen, pair; also `peercli/list.go` and the readers of the farm machine record | 8, in part: findings 1 and 2 |
| 9: loopback bar | in-process servers in `serve_test.go` dial non-loopback names; built servers run with `-test-root` | 9, whole |
| 10: `lym peer link` | peercli doc, deps and harness, overview | 10, whole |
| 11: key line | verbs, harness, `excludedModules`; no test runs the built `lym peer approve` or `revoke` | 11, whole |
| 12: outbound links | `serveStored`, dialer, wait-file list, docs, pattern; `TestOwnUserServerConfinesAPeersRun`'s peer has no destination, so it gets no ask | 12, whole |

## Findings

**1. MEDIUM, design. Card 8 (`08-live-peers.md`, `pairWithDialingPeer`).**
Summary: the own-user pairing writes no farm machine record, and no card covers that record's readers.

`pairWithDialingPeer` "writes no farm setup script". `writeFarmMachineSetup` is what writes `machine.json` (`internal/gatecli/farmmachine.go`), so a hub whose only farm is an own-user peer has no record. The readers missed:
- `FarmBarLine` returns "" when `hubFarmMachines` is empty (`internal/gatecli/farmthrottle.go`, about 383–391), so the status bar shows no farm field for a connected farm.
- `pickFarmMachine` refuses `lym gate farm throttle` with "no farm machine is paired with this machine" and names `pair --ssh ssh://lymfarm@…`, which cannot work for this peer.
- The hub view's farm panel takes its machines from the same records. With none it is in its `Unpaired` state, whose text (`internal/hubview/server_test.go:165`) tells the operator to run `lym gate farm pair`.
- A hub still listed in an earlier farm machine's record gets wrong facts. `connectedRow` (`internal/hubview/farm.go`) returns the one paired row whatever the connected host is, so the own-user farm's slots and holders show under the other machine. `hubThrottle` (`farmthrottle.go:229`) puts that other machine's throttle on the own-user peer's runs.

Fix: card 8 states what each reader does for a peer that dials in, and lists the ones that change. At least `FarmBarLine`, `hubThrottle` and hubview's `connectedRow` need a decision.

**2. MEDIUM, consistency. Card 8 (`ChoosePeer`).**
Summary: `lym peer list` keeps its own copy of the match rule that card 8 changes.

Card 8 skips an own-user peer that only `gate.farm.ssh` matches. `unlinkedHubPeers` (`internal/peercli/list.go`, the `matches` count and switch) counts any record entry at that destination, whatever its mode. For that input `list` names nothing unlinked while the hub has no peer. No card lists `internal/peercli#unlinkedHubPeers`.

Fix: add it under card 8's `Edit`, with `internal/peercli/doc.go` under `Uses`, counting only peers that the choice would take.

**3. LOW, consistency. Card 4 (repository-wide intent).**
Summary: the search `grep -rni "start script"` misses two config texts that promise the install the card removes.

- `internal/gateslot/template.yaml:90`, `gate.farm.ssh`: "lym installs and starts the farm's server there".
- `internal/gateslot/config.go:114`: "the SSH destination this machine installs and starts the farm's server at".

After card 4 no start installs anything. The template line is what an operator reads in `gate.yaml`.

Fix: add both to card 4's targets, as `internal/gateslot/template.yaml` and the `FarmConfig` member, and widen the search to "installs".

**4. LOW, consistency. Card 4 (`listenerLeaser.Farm`).**
Summary: the card rewrites a refusal that an unlisted test asserts.

`TestListenerLeaserFarm_AFarmOfAnotherPeerThanTheChosenOneIsRefused` (`internal/gatecli/farm_test.go:600`) requires "names no peer" and "lym gate farm start" in that message. Card 4 replaces its way forward with a signed release or the peer setup script, and lists only the relay test for the four messages. If the new text drops the start, card 4's own gate fails.

Fix: say that the message keeps `lym gate farm start` as the step that hands over the name, and list the test under `Uses`; or list it under `Edit`.

**5. LOW, consistency. Cards 7 and 8 (`State.ForwardDestination`).**
Summary: card 8's "loses its last caller" holds only if card 7 removes a call it does not mention.

`awaitFarmForward` (`internal/gatecli/farmssh.go`, the `record.ForwardDestination() != destination` case) is a caller beside the replace, start and drain paths. Card 7 re-signs it and keeps `destination`, without saying the call goes. Card 8 deletes the method and does not list `awaitFarmForward`. If card 7 writes `record.For(peer).ForwardDestination()`, card 8 does not build.

Fix: card 7 says that the wait compares the link's `Forward.Destination` directly.

Not settled: card 8 makes any change of a listed live peer drain a running listener. I did not read the later steps of `TestPeerLinkDecidesWhichRunsReachAFarm`, so I cannot say whether one of them relies on the listener surviving such a change.

## Tool calls

1. Grep of test assertions on way-forward texts, state-record readers, protocol literals and `Options.Peer`/`Forward` users: the manifest held no repository-wide search for them.
2. Grep of contracts, plugins, tools, gateslot and the other docs for farm texts: those files were not read before.
3. `peercli/list.go`, part of `farmthrottle.go` and `connection.go`, and the farmserve way forwards: not in the manifest.
4. Loopback use in farmserve tests, `TestChoosePeer`, and runs of the real peer verbs: not in the manifest.
5. `farmdoc.go` and overview lines: not in the manifest. The output was cut, so I judged `farmdoc.go` by its opening alone.
6. The gateslot key texts in full, the throttle and bar code, `hubview/farm.go` and the overview's farm section: one hop beyond calls 2 and 3.

I created no throwaway repository.
