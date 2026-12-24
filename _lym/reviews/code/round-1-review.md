---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerservice/relay.go:269
    summary: "Two relays that reach the same machine are tried at the same time, and the two links that open replace each other, so both can drop."
    fix: "In openRelayed of lymnet/peerservice/relay.go, run at most one try per far machine at a time. Before the loop over wanted, collect the far machines of every entry of d.relayTries whose opening is true, keyed by relayedKey.machine. In the loop, skip a key whose machine is in that set, and add the machine to the set when try.start() reports due. A skipped key needs no timed wake, since tryRelayed ends with d.wakeFarms() and the next look then finds the machine linked through linkedTo, or tries the other relay. Extend the doc comment of openRelayed with one sentence saying that it tries one relay at a time for each machine."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerservice/localnetwork.go:246
    summary: "One sender of forged announcements can keep real machines out of the found list and keep a joined peer's new address untried, which is more than the line in the list and the SSH dial that D17 allows a forged one."
    fix: "In lymnet/peerservice/localnetwork.go: (1) In hear, drop an unknown announcement when four entries of d.heard already have its source address (Address.Addr()), with the four as a named constant beside heardCap. When the table is full and the announcement passes that check, delete the entry heard longest ago and take the new one, instead of dropping the new one. (2) In loginsTo, order the heard addresses of the peer's host key by when this machine last tried each, never tried first, and then by latest heard, before the cut at loginsPerRound. Keep the tried times in a new Discovery field in lymnet/peerservice/discovery.go, a map from netip.AddrPort to time.Time guarded by localMu, set for the addresses loginsTo returns and pruned of addresses no longer in d.heard. Update the comments of heardCap, hear and loginsTo. (3) In docs/gate-farm.md, under Finding machines on the local network, add that someone who forges announcements from many addresses, or copies a machine's announcement, can still hide that machine from a join by name, and that --ssh links it then."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-peer-join.md#Discovery and learning
    summary: "The discovery rule, its WSL bound and the Peers part of docs/gate-farm.md still say that a peer that links by itself is learned only from a tailnet address and, behind the port proxy, only by dialling it, while an introduced peer is learned with neither."
    fix: "In pattern/PATTERN-peer-join.md, open the Rule under Discovery and learning with the words Finding a peer on the tailnet, and limit its last clause to a peer found so, adding that Linking through a relay below holds the rule for an introduced peer. Under The WSL bound, limit the sentence that starts with It learns a peer only by dialling it to connections over the tailnet, and add that a connection through a relay is learned on either side, on the relay's introduction. In docs/gate-farm.md, make the same two changes to the sentence that ends with and learns a peer only by dialling it, and to the sentence that starts with The link adds a peer only for a key the connection proved. Unverified: whether PATTERN.md's index line for peer-join repeats the old wording of the Rule; read it and change it the same way if it does."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: lymnet/farmwire/doc.go:180
    summary: "The protocol description says a link ends on any frame it does not list, and it lists none of the relay frames; it also names Farm as the only thing that makes a connection something other than a link."
    fix: "In lymnet/farmwire/doc.go, before the line that says a link ends on any other frame, add that to a side whose PeerLink sets Relayed the other side also sends FramePeerIntroductions and FramePeerIntroductionKeys, each holding PeerIntroductions, and FramePeerRelayRequest holding a PeerRelay. After the paragraph on farm connections, add one on relayed connections: a dialling side that sets Relay in its verdict opens a connection between a relay and one of its two ends, the answering side repeats that Relay or names a refusal, the connection then carries FramePeerRelayData frames alone, and their bodies are the bytes of a second connection of this protocol between the two ends."
  - id: F5
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerservice/relay.go:566
    summary: "Nothing bounds how many relayed connections one peer can hold open through a relay, though each takes two connections there and either may be an ssh process."
    fix: "In lymnet/peerservice/relay.go, count the relayed connections each asking peer holds, in a new Discovery field guarded by relayMu, a map from the peer's name to a count. Take one in openOnward once its checks passed and before openLeg, and return an error naming the bound when the count is at the cap. Give it back on every path that opens no joined pair: openLeg failing in openOnward, takeLeg failing in answerRelay, and dialLeg failing in answerRelayRequest. Give it back once more when the goroutine of joinLegs ends. Set the cap as a named constant of 4*maxPeerPairings, which leaves room for a link and the farm connections of several far machines."
  - id: F6
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerservice/relay.go:538
    summary: "The warning of a refused relayed connection is never cleared, so only the first refusal of a pair is ever logged as a warning, and each made-up machine name a peer sends adds a key to the warnings map."
    fix: "In lymnet/peerservice/relay.go, key the warning in warnRefusedRelay by the asking peer alone, as \"relay \"+from, and put the machine's name in the logged error with fmt.Errorf(\"to %s: %w\", machine, err), using %q for the name since the peer chose it. Clear that key with d.clearWarning where a connection opens: in the goroutine of takeRelayRequest when answerRelayRequest returns nil, and in the default case of answerRelay after takeLeg succeeded. Change the comment of warnRefusedRelay to say once per episode of the asking peer."
  - id: F7
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerservice/sshlink.go:100
    summary: "A peer's new address heard while a round of SSH sessions runs starts no round, so it can wait up to a minute, though the package doc says it starts one at once."
    fix: "In lymnet/peerservice/sshlink.go, have dialSSHPeers take again bool as dialAll in discovery.go does, false from refresh and true from kicked. While a round runs, a call with again set marks that round to run once more. The round's goroutine then reads the peer record and collects the waiting peers anew before it ends. In the loop type of lymnet/peerservice/discovery.go, replace the atomic sshDialling with a bool and add a bool for the repeat, both guarded by dialMu, so that no kick falls between the last check and the end of the round. Update the comments of dialSSHPeers and of dialMu."
  - id: F8
    severity: LOW
    class: scope
    origin: "lens:code-scope"
    location: internal/peercli/localnetwork.go:116
    summary: "lym peer list hides every found machine that claims a linked peer's name, also when its host key is another one or two machines claim the name, though D17 has both claimants listed."
    fix: "In addLocalNetwork of internal/peercli/localnetwork.go, change the check over record.Peers so that a found machine is hidden when a peer's SSHLink.HostKey equals its host key, or when a peer of its name has an empty SSHLink.HostKey and finding.Named(machine.Machine) holds one machine. A machine that claims a peer's name under another host key than the recorded one, and each of several that claim the name of a peer with no recorded host key, is then listed. For such a machine, let the state text say that the name is also that of a linked peer, in place of the words not linked. In the list case of internal/peercli/cli_test.go that hears septim, osl and twin, add a second septim with another host key and expect both to be listed."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:code-correctness"
    location: docs/gate-farm.md#Linking over SSH
    summary: "The guide says a refused login or host key shows in lym peer list, but for a peer joined by name on the local network a refused host key is left out on purpose and the list shows only that the peer is away."
    fix: "In docs/gate-farm.md, under Linking over SSH, extend the bullet that starts with A refused login or host key shows: a peer joined by name on the local network shows as away when a host key is refused, since another machine may hold its earlier address by then. Make the same exception in lymnet/peerservice/doc.go at the line that says a refused login or host key is the meeting's cause. Leave dialSSHPeer in lymnet/peerservice/sshlink.go as it is."
  - id: F10
    severity: LOW
    class: consistency
    origin: "lens:code-correctness"
    location: docs/gate-farm.md#How a run reaches the farm
    summary: "The guide says a restarting peer service waits until no run it carries is active, but a relay waits only for its own hubs' runs and its own farm server's, so a new lym there cuts the runs it relays."
    fix: "In docs/gate-farm.md, under How a run reaches the farm, change the sentence that says the service waits until no run it carries is active to name the runs of this machine's own hubs and those its own farm server runs. Add after it that a relay does not wait for the runs it relays between two other machines, which it cannot tell from other traffic, so they end with no verdict and go the way of any failed farm attempt. D18 accepts that end, so drain in lymnet/peerservice/drain.go stays as it is."
  - id: F11
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-lym-files.md:134
    summary: "The list of what the peers directory holds lacks the new record of the machines heard on the local network."
    fix: "In pattern/PATTERN-lym-files.md, after the sentence that names netdirs.PeerServiceStateName, add one that says the running service records the machines it hears on the local network in netdirs.PeerLocalStateName, with its lock."
  - id: F12
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gatecli/farmpeer.go#peerCause
    summary: "Two refusals still name the tailnet or --ssh as the only ways to link, and two descriptions still say farm connections run over the tailnet or over SSH alone."
    fix: "In peerCause of internal/gatecli/farmpeer.go, end the PeerNoneLinked text as unlinkedWayForward in internal/peercli/list.go ends, by adding that on one local network `lym peer join <machine>` links the two. In uncoveredRefusal of lymnet/farmserve/peers.go, name `lym peer join <machine>` on one local network beside `lym peer join --ssh <destination>`. In the comment of farm.transport in internal/gateslot/template.yaml, and in docs/overview.md at the sentence that says the two machines' peer services carry every farm connection, add through a relay to the ways. Unverified: whether a test compares the template's comment text; run the tests of internal/gateslot after the change."
  - id: F13
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: lymnet/farmwire/pairing_test.go:165
    summary: "The tests that pin the wire's field names and frame numbers cover none of the new relay messages, so a rename or renumbering that breaks relaying between two builds would pass."
    fix: "In lymnet/farmwire/pairing_test.go, add three rows to the FieldNames table: farmwire.PeerIntroductions{} with machines; farmwire.PeerIntroduction{} with machine, public_key,omitempty, sends,omitempty and farms,omitempty; and farmwire.PeerRelay{} with machine, from_relay,omitempty and request,omitempty. In the FrameTypeValues case, append FramePeerIntroductions, FramePeerIntroductionKeys, FramePeerRelayRequest and FramePeerRelayData to got, and 35, 36, 37 and 38 to want."
---

The diff builds D17, D18 and the glossary lines of D16, and nothing in it blocks.
The four MEDIUM findings are a race between two relays, forged announcements that crowd out real ones,
and two documents that contradict the new code.

I ran `lym gate test --tier tier1` over `lymnet/peerservice`, `lymnet/peerengine` and `internal/peercli`: 196 tests passed and none failed.
Everything else here rests on reading the code.
No test covers the cases of F1, F2 and F5 to F7, and I did not reproduce them by running.

### [MEDIUM] Two relays to one machine open two links that replace each other

**Location:** `lymnet/peerservice/relay.go:269`
**Issue:** `openRelayed` keys its tries by relay and machine, and checks `linkedTo` only before it starts them.
With two relays that introduce the same machine, both tries start in one pass and both exchanges can finish.
In `link` (`lymnet/peerservice/link.go:216`) both connections have rank 0 and the same dialling side,
so no case of the switch turns the second one away and it closes the first.
When the two ends finish the two exchanges in opposite orders, each end closes the connection the other one kept.
Both links then drop, with any run on them, and the tries start again.

### [MEDIUM] Forged announcements crowd out real machines

**Location:** `lymnet/peerservice/localnetwork.go:246`
**Issue:** D17 says a forged announcement "gets at most a line in the list and an SSH dial".
`hear` drops every unknown announcement once 64 are held, so one sender that keeps 64 forged ones fresh hides every machine not heard before.
`loginsTo` tries only the three latest addresses of a host key.
The fingerprint is public, so newer forged addresses keep a joined peer's real new address untried.
Both work from a single source address.
`ReadLocalFinding` also keeps the latest address per name and host key, so a copied announcement makes a join by name fail at the host key check.
That last case keeps `--ssh` as its way out, so the fix only documents it.

### [MEDIUM] The discovery rule contradicts learning through a relay

**Location:** `pattern/PATTERN-peer-join.md`, Discovery and learning
**Issue:** The rule adds a peer that links by itself only "from an address this machine's tailnet status lists",
and the WSL bound says the service "learns a peer only by dialling it".
An introduced peer links by itself with no such address.
`learnAndAgree` (`lymnet/peerservice/exchange.go:241`) also lets the answering side behind a port proxy learn a relayed caller.
The new section Linking through a relay in the same file allows both, so the code is right and the older text is stale.
`docs/gate-farm.md` repeats both sentences.

### [MEDIUM] The protocol description leaves out the relay frames

**Location:** `lymnet/farmwire/doc.go:180`
**Issue:** The package doc lists what an open link carries and then says "A link ends on any other frame."
`takeFrame` (`lymnet/peerservice/link.go:384`) now also takes introductions, keys and relay requests.
The doc also names `Farm` as the only field of a verdict that turns a connection into something other than a link, and `Relay` now does so too.

### [LOW] Nothing bounds the relayed connections of one peer

**Location:** `lymnet/peerservice/relay.go:566`
**Issue:** `relayFrames` bounds how often a peer asks over the link, not how many connections it holds open,
and a peer that dials the relay itself passes no such rate.
Joined pairs run on `linkWork`, outside the 16 slots for opening connections.
The peer is a machine the operator linked, so this guards against a faulty peer more than a hostile one.

### [LOW] The warning of a refused relayed connection never clears

**Location:** `lymnet/peerservice/relay.go:538`
**Issue:** No `clearWarning` call uses the key that `warnRefusedRelay` sets, so a second episode is logged at Debug only.
The key also holds `names.Machine` as the peer sent it, so each made-up name stays in the map for the life of the service.

### [LOW] A new address heard during a round of SSH sessions waits for the next minute

**Location:** `lymnet/peerservice/sshlink.go:100`
**Issue:** `hear` kicks the loop for a new address, and `dialSSHPeers` returns at once while an earlier round runs.
Nothing repeats the round, unlike `dialAll`, which keeps a `redial` mark for this.
`lymnet/peerservice/doc.go` says such an address "starts a round at once".

### [LOW] The list hides machines that claim a linked peer's name

**Location:** `internal/peercli/localnetwork.go:116`
**Issue:** `addLocalNetwork` skips a found machine whose name is a linked peer's, whatever host key it shows.
When two machines claim that name, `lym peer join <name>` is refused over the conflict, and the list shows neither of them.
D17 has both listed with their addresses.

### [LOW] A refused host key of a peer on the local network does not show in the list

**Location:** `docs/gate-farm.md`, Linking over SSH
**Issue:** `dialSSHPeer` (`lymnet/peerservice/sshlink.go:148`) leaves out a refused host key when the peer has a recorded one,
since the address may be another machine's by then.
That reason holds, but the guide and the package doc promise the refusal shows in `lym peer list`.

### [LOW] The guide says a restarting service waits for every run it carries

**Location:** `docs/gate-farm.md`, How a run reaches the farm
**Issue:** `drain` waits for this machine's farm server and its own hubs' runs.
A relay cannot see what it passes on, so a new `lym` there cuts the runs it relays, which the guide does not say.

### [LOW] The peers directory's file list lacks the local network record

**Location:** `pattern/PATTERN-lym-files.md:134`
**Issue:** The entry lists the files of the peers directory by constant.
`netdirs.PeerLocalStateName` and its lock are new there and not listed.

### [LOW] Texts that name the ways to link are out of date

**Location:** `internal/gatecli/farmpeer.go`, `peerCause`
**Issue:** `unlinkedWayForward` in `internal/peercli/list.go` gained the join by name on a local network, and this twin did not.
`uncoveredRefusal` in `lymnet/farmserve/peers.go` offers only `--ssh` where no tailnet is shared.
The comment of `farm.transport` in `internal/gateslot/template.yaml` and one sentence of `docs/overview.md` leave out the relay.

### [LOW] The new wire messages and frame numbers are not pinned

**Location:** `lymnet/farmwire/pairing_test.go:165`
**Issue:** The two tables fix the names and numbers that builds of different ages share.
The diff added `relay` and `relayed` to existing rows, but no row for `PeerIntroductions`, `PeerIntroduction` or `PeerRelay`.
Frame types 35 to 38 are missing from the number check too.

## Rejected

- code-correctness F6, that an introduction gives a machine's role toward the relay and not toward the reader: the field's comment says "as the relay knows it", D18 asks for the role, and no receiver reads it, since the two ends tell each other their roles over their own connection.
- code-correctness F4 as a code defect in `drain`: D18 lets relayed runs end with no verdict when the relay goes away, so only the guide's sentence is wrong, which F10 holds.
