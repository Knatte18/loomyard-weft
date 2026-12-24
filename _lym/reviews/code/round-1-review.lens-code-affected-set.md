```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens, meaning what the diff's changes force outside the lines it touches.

**List: each change and the set I found**

1. **New link frames 35-38, `PeerLink.Relayed`, `PeerVerdict.Relay`**
   - Covered: `messages.go`, `peerproof.go`, the pinned field names, `takeFrame`, `exchange`, and the gating of frames on `Relayed`.
   - **Not covered:** the protocol text in `lymnet/farmwire/doc.go` (F1).
   - Three new JSON types are not pinned: `PeerIntroductions`, `PeerIntroduction` and `PeerRelay` (F5).
2. **New state file `local-network.json` and its lock**
   - Covered: `netdirs`, read and write through `internal/records`.
   - **Not covered:** the peers-directory list in `pattern/PATTERN-lym-files.md` (F2).
3. **A peer can be learned through a relay (`Sighting.Relay`, `Peer.Via`)**
   - Covered: `samePeerLearned`, `rename`, `admit`, `removeEntry`, `Leave`, and the new relay sections of the docs and PATTERN.
   - **Not covered:** older sentences in `PATTERN-peer-join.md` and `docs/gate-farm.md` (F3).
4. **New ways to link: by name on a local network, or through a relay**
   - Covered: `peercli` list and block texts, `discovery.go`'s idle warning, the glossary.
   - **Not covered:** two refusals, a config template comment and `docs/overview.md` (F4).
5. **`Meeting.Relay`**
   - `peercli/list.go` and `gatecli/farmpeer.go`: covered.
   - `creelcli/slackbridge.go`, `slackengine/bridgeout.go` and `farmlive`: they read only `Linked`, `Mail` and `Cause`, so nothing is forced.
6. **`State.Calls`, `Link.Calls`, `farmlisten.Calls`, `Hub.Calls`**
   - Covered: `For`, `stateRecord`, the listener doc, `cmd/lym/hubfacts.go` and its contract test's ignore list.
   - `gatecli/farmlistenerstart.go` reads `ActiveRuns`, whose meaning is unchanged.
7. **`openAdmission`, `peerRuns`, `linkBar` and `refused()` signatures:** all callers and test seams are updated.
8. **Farm refusal text gains the absent relay:** `farm_test.go` has the row. The hub view does not read this text.
9. **Hub view's farm panel (`internal/viewcli/farm.go`):** it reads roles only and shows no link way, so nothing is forced.
10. **Glossary:** `glossary.md` is covered. `glossary-core.md` has no line for role or relay, so none is due.
11. **Wake-ups:** `daemonwakeups_test.go` and `PATTERN-daemon-wakeups.md` are covered.
12. **`PATTERN.md`'s index line for peer-join** already names the relay and the LAN announcement. The directive declares no PATTERN changes.
13. **Stencils:** none changed. **Commit messages:** no departure trailer, and none was needed that I found.

**Findings**

**F1, MEDIUM, consistency: `lymnet/farmwire/doc.go:175-186`**
- The package's protocol description omits the relay frames and now states something false.
- It lists what an open link carries and closes with "A link ends on any other frame." Links now also carry `FramePeerIntroductions`, `FramePeerIntroductionKeys` and `FramePeerRelayRequest`.
- It describes only `Farm` as turning a connection into something other than a link. A verdict's `Relay` now does so too, followed by `FramePeerRelayData` frames alone.
- Evidence: `lymnet/farmwire/doc.go:180-186`; `lymnet/farmwire/messages.go` (frames 35-38); `lymnet/peerservice/link.go`, `takeFrame`.
- Fix: describe the three link frames, their `Relayed` condition and the relay connection there.

**F2, MEDIUM, consistency: `pattern/PATTERN-lym-files.md:130-137`**
- The rule document lists every file of the peers directory by its `netdirs` constant. The new `netdirs.PeerLocalStateName` and its lock are missing.
- Evidence: `pattern/PATTERN-lym-files.md:134` lists `PeerServiceStateName` but no local-network record; `lymnet/netdirs/netdirs.go` adds the constant; `localnetwork.go`, `localPaths`, writes it there.
- Fix: add the record and its lock to that bullet.

**F3, MEDIUM, consistency: `pattern/PATTERN-peer-join.md` "Discovery and learning" and "The WSL bound"; `docs/gate-farm.md`, Peers section**
- Unchanged sentences contradict learning through a relay.
- The PATTERN rule says a peer that links by itself is found "only on this machine's tailnet addresses", and is added only "from an address this machine's tailnet status lists". Introduced peers also link by themselves, and are added with no such address.
- The WSL bound says the service "learns a peer only by dialling it". `learnAndAgree` sets `hidden` to false for a relayed connection, so an answering WSL machine learns the caller.
- The guide repeats both: "The link adds a peer only for a key the connection proved, from an address the machine's tailnet status lists", and "learns a peer only by dialling it".
- Evidence: `lymnet/peerservice/exchange.go:241`; `lymnet/peerengine/learn.go`, the `!sighting.Vouched && !relayed` case.
- Fix: name the relay as the exception in each sentence, or limit each to connections over the tailnet.

**F4, LOW, consistency: texts that still name only the tailnet and `--ssh`**
- `internal/gatecli/farmpeer.go:124`: the no-linked-peer refusal says two machines link "when both are untagged nodes of one tailnet user". Its twin at `internal/peercli/list.go:32` gained the local-network join, and this one did not.
- `lymnet/farmserve/peers.go:67-68`: the uncovered-peer refusal offers only `--ssh` where no tailnet is shared.
- `internal/gateslot/template.yaml:100` and `docs/overview.md:1332`: farm connections run "over the tailnet or over SSH", with no relay.
- Fix: add the join by name to the two refusals, and the relay to the two descriptions.

**F5, LOW, consistency: `lymnet/farmwire/pairing_test.go:162-172`**
- The table of pinned wire field names gained `relay` and `relayed`, but no rows for the new messages `PeerIntroductions`, `PeerIntroduction` and `PeerRelay`.
- The table pins the comparable messages `PeerFarm`, `PeerFarmRequest` and `PeerMail`. A renamed field in a new message would pass this test and break links between builds.
- Evidence: `lymnet/farmwire/pairing_test.go:165-172`; `lymnet/farmwire/messages.go`, the three new types.
- Fix: add three rows to that table.

**Tool calls (4)**
1. Searched for readers of meetings and SSH links, and for texts naming the ways of a link. The manifest held only the peer packages and `gatecli`.
2. Searched for docs of the peer verbs, `farmwire/doc.go`'s frame text and uses of the state-file constants. The manifest did not include `farmwire/doc.go`.
3. Checked other uses of "relay" in the glossary and `PATTERN.md`, and the hub view's farm panel. That panel's code was not in context.
4. Read `farmwire/doc.go:160-208`, the peers-directory part of `PATTERN-lym-files.md`, `farmserve/peers.go`, `creelcli/slackbridge.go` and `docs/overview.md:1322-1340`. Earlier searches showed only single lines, and the `PATTERN-lym-files` text had been cut off.

I created no throwaway repository.
