```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the decisions that ask for it.

**Decisions.** D5 is the only `###` decision. The `Added after Discussion` entries are: arbiter and parent F14 (OSL46 settings), F2 (PATTERN-test-isolation stays), and F9 (an own-user runner serves no sender that has a farm user). The PATTERN-gate-farm declaration is a further item to build.

**Per change → decision.**
- `farmserve/entry.go` (`RunEntry`, `port`, `start`, `packages`, refuse), `cmd/lym/farm.go` `farmEntryCommand` → D5 (card 1). Traced.
- `farmserve/dial.go` loopback bar with `pinnedPort`, `AnyLoopback`, `barsRemote` → D5 "dials no other loopback port" (card 9). Traced.
- `peerengine/setup.go`, `sshwords.go`, `ssh.go`, `dirs.go`, `Record.SSH` and `Setup`, and `MakeOffer`'s `FarmUser` path → D5 peer setup script (card 2). Traced.
- `record.go`/`policy.go` `RevokedPeer.Setup`, `dropAppliedRevokes`, `droppedHubs`, and the `setup-applied` file → D1 "ports stay pinned until the script reruns" as D5 rewrites on approve and revoke. Forced by that traced change. The narrowing-approval part (`droppedHubs`, a revoked entry for a dropped hub's port) is an extension, but it is needed for the `permitlisten` safety bound.
- `gatecli/farmssh.go`: `peerForward`, `askFarmPort`, the `-R <port>:host:port` form, `entryFailure`, and `start` and `packages` sent as command words → D5 (cards 3, 4, 7). Traced.
- `gatecli/farmssh.go` start script removal, `farmmachine.go` key removal, the farm setup script without sshd and keys → D5 "sender's farm setup script" (card 5). Traced.
- `farmlisten` per-peer links, `Others`, `For`, `HeldFarms`, `LeaseRequest.Peer`, `ProtocolVersion` 16 → D5 "one connection per live peer" (cards 6 and 8). Traced.
- `farmlisten/forward.go` `ClaimForward` (`peerengine/claim.go`) → D5 "two hubs sharing an origin share the pinned port, one holds the forward". Traced.
- `farmcore` `PeerLink`, `PeerEntry.OwnUser`, and the drain facts → D5 (card 8). Forced by live peers.
- `farmserve/link.go`, `ownuser.go` `Senders`, `cmd/lym/farmownuser.go` → D5 outbound sessions, `hubs` and the redial (card 12). Traced.
- `peercli/link.go`, `gatecli/farmlink.go` `RelayFarmLink` → D5 `lym peer link` relay (card 10). Traced.
- `peerengine/linkline.go`, `peercli/verbs.go` approve and revoke sync, `ownUserOfferNote` → D5 "approve writes the relay line, revoke removes it", and "serve on --own-user says each sender needs a new offer" (card 11). Traced.
- F9: `refusalToLogIn` in `link.go` refuses a sender whose destination logs in as the farm user → traced.
- `gatecli/pair.go` `pairDialingPeer`, `pairWithDialingPeer`, `farmthrottle.go`, `FarmBarLine`, `farmStatusOf` `others` → plan cards 8 and 12 (the cards name `pairWithDialingPeer`, `FarmBarLine` and `farmThrottle`). D5 text does not name pair or the throttle, so these are plan-licensed only. Not a finding.
- `gatecli/farm.go` `RefuseHubDaemonInTent` moved to the start of `runFarmStart`: this refuses every tented start, not only `--repin`, and the "live listener needs no start" exemption is gone. D5 and the Goal do not ask for it, and card 4 or 5 may. I did not read those cards, so I can't confirm it. See LOW finding 3.
- `lymdirs` constants, `farmwire.ForwardReadyLine` moved from `farmlisten` and the doc.go changes → forced by the traced changes.
- `cmd/lym` tests (`unboundedWaitFiles`, `spawnObservabilityAllowedSpawners`, `sandbox_coverage_test`) → forced.
- `pattern/*` → gate-farm is the declaration. `cli-cobra`, `daemon-wakeups`, `lym-files` and `lym-release` are forced doc edits. `PATTERN-test-isolation` is untouched, so F2 holds.
- F14 (OSL46): no probe was added, so the accepted gap holds.
- `sshkit/forced_linux.go` and `farmkit.Handoff` → test support for the D5 acceptance criterion. Forced.

**Per decision.**
- D5: built, by everything above.
- Acceptance criterion: the entry test (`TestFarmEntryServesItsCommandWordsAlone`), the relay test (`TestAnOwnUserRunnerTakesRunsOverThePeerLink`) and `TestPeerLinkRefusesAllButAnApprovedPeersHub` exist. Whether the farmkit tier1 test pins relay take-and-finish, a non-naming hub refused, and a revoke removing the relay line is the correctness lens's to judge.
- F2, F9, F14, the PATTERN-gate-farm declaration: built or held.

**Findings.**

1. LOW, scope. `AllowStreamLocalForwarding no` is added to the sshd drop-in at `internal/peerengine/setup.go:177`. D5 lists the drop-in settings as port, root login, gateway ports, keepalive and `AllowTcpForwarding remote`, and adds nothing else. It is a hardening beyond the record, arguably within "a login opens no local forward", but unlisted. Fix: drop it, or get the parent to rule it in.

2. LOW, scope. A narrowing re-approval now adds a `Revoked` entry for the dropped hub's ports (`record.go` `droppedHubs` and `withRevokedPorts` in `Approve`). D5 and D1 name this only for revoke. It is a defensible extension, since the applied key line still carries the dropped `permitlisten`. Unrequested by the text, so it is worth a ruling.

3. LOW, scope. `internal/gatecli/farm.go` (`runFarmStart`, around lines 513–543 of the diff of `farmssh.go`): a tented `lym gate farm start` is now refused unconditionally. The "a live listener needs no start" exemption and the `repin`-only guard were removed. The rationale in the diff is that the peer key lies in the credential dir. D5 does not state it, and I did not read cards 4 and 5. The parent should confirm a card licenses it.

I made 1 tool call: a grep of the plan cards (08, 12, 06, 07) for pair, throttle, status and `ProtocolVersion`, plus a `git diff --stat` of the root files. My context lacked the card text.

I created no throwaway repositories.
