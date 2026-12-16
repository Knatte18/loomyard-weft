---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/02-peer-setup-script.md:99
    summary: "The drop-in leaves AllowStreamLocalForwarding at its default yes, so a peer key with port-forwarding can open unix-socket forwards and reach the farm server's handoff socket past its forced command"
    fix: "In card 2's script step 5, add `AllowStreamLocalForwarding no` to the settings the drop-in holds, and say why: `port-forwarding` lifts the key's forwarding bar for unix sockets too, `permitlisten` and `AllowTcpForwarding remote` bound TCP alone, and `handoff.sock` in the install directory takes a pairing of any peer name. The tier1 setup test already checks the drop-in's lines, so name this line among them. Read: sshd_config(5) on this machine states the default `yes` and that the setting is apart from AllowTcpForwarding. Unverified: that sshd ties unix-socket forwards to the key's port-forwarding option, which the man pages do not state; the added line closes the path either way."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:repo-invariants
    location: _lym/plan/04-start-word.md:129
    summary: "TestFarmPair's new step starts a farm server through sshkit and the farm entry, which the PATTERN-test-isolation entry forbids, and the card edits only the background file while no PATTERN change is declared"
    fix: "Choose one. Either the parent records a `changes` entry for `PATTERN-test-isolation` in the decision record's `## PATTERN changes`, after which the overview copies the bullet and card 4 adds `PATTERN.md` under Edit with the entry's whole new line fenced, allowing a farm server that the farm entry a test drives starts. Or keep the entry as it is: card 4 drops its edit of the background's rule and the part of the TestFarmPair step that starts a server, and the step checks only what `lym gate farm start` sends through the stand-in, leaving the started server to card 1's test, whose entry runs under `lymbin.StartFarm`. Unverified: that the narrower step still fails on a lost slot count."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/02-peer-setup-script.md:89
    summary: "Root opens, writes and signals through paths the farm user owns: a fixed or predictable temporary file and the lock file in the install directory can be planted links, and the pid file can name any process; the card states no bound"
    fix: "In card 2's script step 3, do every step inside the install directory as the farm user, through `runuser -u` with `lymdirs.FarmUserName`: take the lock, read the pid file, send SIGTERM, and write the new `lym` from the script's stdin to a temporary file beside the target and rename it. Root only opens the operator's `lym` and pipes it in. State the bound in the Intent: what the farm user plants there is followed with the farm user's own rights alone, so it can neither redirect a root write nor have root end another user's process. Unverified: that `runuser` is present on every farm distribution; it ships in util-linux."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/02-peer-setup-script.md:111
    summary: "A port is held back after a revoke only; an approval that names fewer hubs frees the dropped hub's port at once while the applied key line still permits that peer to listen on it"
    fix: "In card 2, have `Approve` on a farm-user machine put the ports of the hubs an approval drops into the peer's `Revoked` entry with the revision of that approval, through `withRevokedPorts`, so `dropAppliedRevokes` frees them by the same comparison. Change the `RevokedPeer` comment to cover a narrowed peer. `peercli`'s `runList` already lists a peer that is both approved and in `Revoked` as approved alone. Add the case as a step of `TestPolicyFileFollowsEveryChange`'s first row."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/03-package-probe-word.md:58
    summary: "entryFailure trusts every `lym farm:` line to name its way forward, but an installed lym of a build without the entry mode prints the unknown-mode line, whose way forward is another farm mode"
    fix: "In card 3's `entryFailure`, judge exit 2, the farm modes' usage exit in `cmd/lym/farm.go`, ahead of the `lym farm:` line. Word it as an installed `lym` older than the farm entry, and name the two ways past it: a signed release of this build or later, and a run of the farm machine's peer setup script with the operator's `lym` of this build. Name the input in the Intent: a sender on an earlier release pushes it to a server that runs the operator's hand-installed `lym`, which reports no running release. Also say in card 2, beside its sentence on an older operator's `lym`, that this opposite case exists."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/07-pinned-forward.md:73
    summary: "One given-up forward drains the listener in any moment it holds no farm, so an unreachable peer ends another peer's working forward during a short loss or before its first dial; the claim that this is as today is also wrong"
    fix: "In card 7, have `drainingWithForward` drain for given-up forwards only while the listener holds no farm, every forward it keeps is given up, and no link is redialing or awaiting its first dial. Say that a listener with a peer that dials in by itself never drains for a forward. Drop the words `as today`: today a given-up forward drains whatever the listener holds."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/07-pinned-forward.md:81
    summary: "greet sends the loopback candidate whenever a link keeps a forward, also while its port is unknown, so a farm still dialing directly is told 127.0.0.1:0 and stores it as its only candidate"
    fix: "In card 7, have `greet` send the loopback candidate only while the link's recorded port is above 0, and `Options.Candidates` otherwise. Name the input: a hub switched from `direct` to `ssh`, whose farm dials a stored direct address before the first `port` ask succeeds."
  - id: F8
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/10-peer-link-relay.md:67
    summary: "A listener the relay starts inherits sshd's bare environment, so a toolchain on the operator's own PATH does not resolve, and the listener provisions none until something replaces it"
    fix: "In card 11, have `linkLine` put the PATH of the approving `lym` ahead of the command, quoted as the path of `lym` is, so the forced command reads `PATH=<path> <lym> peer link <peer>`, and have `TestPeerVerbs` expect it in the exact line. In card 10, say that the listener `ensureFarmListener` starts reads its toolchain on that PATH, as a gate call's does. `runFarmListen` reads the toolchain at start and again each minute in its own environment, so a bare PATH is never repaired from inside. Unverified: what PATH sshd gives a session on the operator's machine, which its sshd build and PAM set."
  - id: F9
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/00-overview.md:62
    summary: "The plan has an own-user runner pass over every sender whose offer logs in as the farm user, while D5 has the runner hold sessions to each sender it serves; no entry of the decision record licenses the narrowing"
    fix: "Choose one. Either the parent records an `Added after Discussion` entry under D5 accepting that an own-user runner serves no sender that also has a farm user, and the plan's shared decision and card 12 stay. Or the plan builds the missing part: an offer from a farm-user machine carries a second destination, the operator's own account, for a runner that dials out, with the cards that change the offer, the record and card 12's destination choice."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:affected-set
    location: _lym/plan/08-live-peers.md:99
    summary: "Pairing with a peer that dials in writes no farm machine record, and no card covers that record's readers: the status bar, the throttle and the hub view's farm panel"
    fix: "In card 8, add `internal/gatecli#FarmBarLine` and `internal/gatecli#execution.farmThrottle` under Edit and state each rule: the bar also draws its field for a hub whose listener record names a peer, with no throttle part when no farm machine is paired; a call whose chosen peer serves as its own user is under no farm machine's throttle. State as accepted gaps that `lym gate farm throttle` covers no peer that dials in, and that the hub view lists farm machines from the record alone, so such a peer has no row and, for a hub with one earlier farm machine, shows under that row through `connectedRow`. The targets passed `validate-plan --overlay` with the other fixes."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/08-live-peers.md:68
    summary: "lym peer list keeps its own copy of the gate.farm.ssh match rule, so it reports nothing unlinked for a hub whose one match is the own-user peer that card 8 skips"
    fix: "Add `internal/peercli#unlinkedHubPeers` under card 8's Edit. It counts a match only for a peer that does not serve as its own user, or that `gate.farm.peers` names, and its line for the skipped peer names `gate.farm.peers` as the key to set. Leave `internal/peercli/doc.go` off card 8, since cards 10 and 11 edit it and `uses-later-target` refuses it under Uses."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/08-live-peers.md:100
    summary: "Card 8 falsifies texts it does not edit: gatecli's doc.go on every farm path going to the chosen peer's destination, the JoinFacts and JoinDue comments, and the overview's account of pair"
    fix: "Add `internal/gatecli/doc.go`, `internal/farmcore#JoinFacts`, `internal/farmcore#JoinDue` and `docs/overview.md` under card 8's Edit. Remove `internal/gatecli/doc.go` from the Uses of cards 1, 3, 4, 5, 6, 7 and 8, since `uses-later-target` refuses it there once card 8 edits it and a later card's Edit satisfies `doc-go-unlisted` for them. Say in card 8's Intent that the texts cover a peer with no destination. This set passed `validate-plan --overlay`."
  - id: F13
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/10-peer-link-relay.md:72
    summary: "PATTERN-cli-cobra's background lists the packages peercli calls, and cards 2 and 10 add selfexec, gatecli, hubregistry and hubgeom with no card editing it"
    fix: "Add `pattern/PATTERN-cli-cobra.md` under card 10's Edit, and say that its `peercli` bullet gains `selfexec`, `gatecli`, `hubregistry` and `hubgeom`."
  - id: F14
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/12-own-user-links.md:102
    summary: "PATTERN-daemon-wakeups's background describes each unbounded wait, and no card adds the sender loop of link.go or corrects the forward's bullet, which says the forward gives up after a capped count"
    fix: "Add `pattern/PATTERN-daemon-wakeups.md` under an Extends group of card 12, with a bullet for `internal/farmserve/link.go`: it asks each sender once a minute, at least a second apart, waits by the doubling backoff after a failed ask, and spawns one ssh per ask. Add the same file under card 7's Edit, and say that the forward's bullet now has the sessions go on at the ceiling wait after the capped count."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/04-start-word.md:127
    summary: "The text card 4 gives PATTERN-lym-release says only a farm's first lym is the operator's own, while card 2's script installs the operator's lym on every run that finds another one"
    fix: "In card 4, have the background say that each run of the peer setup script installs the operator's own `lym`, over a signed release too. Have the card also limit the bullet on a hub of a build from before the rule to a farm machine whose peer setup script has not run, since the forced command refuses that hub's bash program afterwards."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-start-word.md:124
    summary: "The search for `start script` misses two gate config texts that say lym installs the farm's server over SSH, which no start does after card 4"
    fix: "Add `internal/gateslot/template.yaml` and `internal/gateslot#FarmConfig` under card 4's Edit and `internal/gateslot/doc.go` under its Uses. Name a second search in the Intent, `grep -rni \"installs and starts\"` over the same directories. Both texts then say that lym starts the farm's server at that destination."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-start-word.md:118
    summary: "Card 4 rewords the refusal of a farm that names no peer, and an unlisted test requires `lym gate farm start` in that text"
    fix: "In card 4, say that this refusal keeps `lym gate farm start` as the step that hands the farm its name, after the two ways its `lym` changes, and list `internal/gatecli#TestListenerLeaserFarm_AFarmOfAnotherPeerThanTheChosenOneIsRefused` under Uses."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/07-pinned-forward.md:83
    summary: "Card 8 deletes State.ForwardDestination as uncalled, but awaitFarmForward calls it today and card 7 does not say the call goes"
    fix: "In card 7, say that `awaitFarmForward` compares the destination of the link's own `Forward` record directly and no longer calls `State.ForwardDestination`, so card 8's delete builds."
  - id: F19
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/02-peer-setup-script.md:70
    summary: "A farm-user machine whose record holds own-user mode may offer its operator's own destination, so MakeOffer would store that port as the farm sshd's, and two plan texts wrongly say such an offer is refused"
    fix: "In card 2, have `MakeOffer` store the destination only when it logs in as `lymdirs.FarmUserName`, which `farmcore.ParseDestination` tells. In the overview's decision on senders with a farm user and in card 12's matching bullet, say that the offer is held to the farm user's destination only while the record's mode is not own-user."
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/08-live-peers.md:92
    summary: "The listener's no-farm reason still sends the operator to `lym gate farm start`, which card 8 makes refuse for a peer that dials in by itself"
    fix: "Add `internal/farmlisten#State.DownReason` under card 8's Edit and remove it from card 6's Uses, which `uses-later-target` would refuse. Its no-farm text keeps its present opening, which `TestDownReason` asserts, and adds that a peer serving as its own user connects once `lym machine start` runs on it."
  - id: F21
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/12-own-user-links.md:76
    summary: "A peer revoked on the runner gets no further session by the card's text, but each hub's dial loop asks by itself and ends only when the sender stops listing the hub"
    fix: "In card 12, have `open` read `OwnUser.Senders` anew before it asks `hubs`, end the loop when the sender is no longer in the record, and use the destination read then, so a replaced offer takes effect at the next redial too."
  - id: F22
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/11-relay-key-line.md:43
    summary: "SyncLinkLine's lock is a new file in the peers directory with no stated name, and PATTERN-lym-files's account of that directory is not extended for it"
    fix: "In card 11, say that the lock's path derives from `Dirs.RecordPath` with a suffix constant in `internal/peerengine`, as the record lock's does, and add `pattern/PATTERN-lym-files.md` under an Extends group."
  - id: F23
    severity: LOW
    class: scope
    origin: handler
    location: _lym/plan/04-start-word.md:107
    summary: "The dropped start subtest also checks that the server's command line holds no farm token, and neither card 4's list nor card 1's test keeps that check"
    fix: "In card 1's `start` subtest, read the detached server's command line from `/proc` by the pid in the install directory's pid file, and check that it holds the serve mode and not the token. Name the check's new place in card 4's list of where the subtests go. Unverified: that the moved check fails when a start puts the pairing in the arguments."
  - id: F24
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/plan/01-farm-entry.md:125
    summary: "The planned `farm entry septim` row of TestFarmModeArgs tests nothing new, since farmModeArgs takes any words after `farm` and the row FarmWordIsStripped covers that"
    fix: "Drop `cmd/lym#TestFarmModeArgs` from card 1's Edit and the sentence on its new row. The tier1 entry test runs the mode through the built binary."
---

# Plan review, round 1

The plan covers D5 and holds together in most places, but two findings block it.
F1 lets a peer's key past its forced command, and F2 breaks a PATTERN entry no change declares.

All three lens forks first failed on refused API connections; each was resumed and returned a report.
The fixes that add or move targets in F10 to F14, F16, F17, F20 and F22 passed one combined `lym loom validate-plan --overlay` run, with no blocking finding.
Dropping the target in F24 was not part of that run.

### [BLOCKING] The sshd drop-in leaves unix-socket forwarding open
**Location:** `_lym/plan/02-peer-setup-script.md:99`
**Issue:** D5 bounds a farm-user login to its forced command and a remote forward on its own pinned ports.
The drop-in restricts TCP forwarding alone.
`AllowStreamLocalForwarding` is a separate setting whose default is `yes`, and each peer's key line carries `port-forwarding`.
A forward to `/var/lib/lymfarm/handoff.sock` runs as the farm user, and `answerHandoff` in `internal/farmserve/handoff.go` joins a pairing of any peer name.
That defeats the peer check card 1 puts in the entry.

### [BLOCKING] A test starts a farm server outside lymbin
**Location:** `_lym/plan/04-start-word.md:129`
**Issue:** The `PATTERN-test-isolation` entry says "a farm server started only through `lymbin`".
Card 4's `TestFarmPair` step starts one through `sshkit.ForcedCommand`, `unshare` and the farm entry.
The card changes the background file to allow it, while the entry's line in `PATTERN.md` stays and contradicts it.
The decision record and the overview declare a change to `PATTERN-gate-farm` alone.

### [MEDIUM] Root follows what the farm user planted
**Location:** `_lym/plan/02-peer-setup-script.md:89`
**Issue:** The install directory belongs to the farm user, whom `PATTERN-lym-release` already treats as reachable by a hostile paired machine.
Step 3 has root open the lock file, write a file beside the target and signal the pid a file there names.
A planted link or pid turns each into a root write or kill of the farm user's choosing, and root there reaches the Windows host.

### [MEDIUM] A narrowed approval frees a port too early
**Location:** `_lym/plan/02-peer-setup-script.md:111`
**Issue:** `pinHubs` in `internal/peerengine/record.go` counts only the ports of the hubs the new approval names.
The dropped hub's port can go to another peer while the applied key line still permits the first peer to listen on it.
Card 2 names that hazard as its reason for holding a revoked peer's ports.

### [MEDIUM] An older installed lym answers with a wrong way forward
**Location:** `_lym/plan/03-package-probe-word.md:58`
**Issue:** `farmExitUnknown` prints a `lym farm:` line that names other farm modes, and exits 2.
A `lym` without the `entry` mode gives that answer to every login, and `entryFailure` relays it as the step to take.

### [MEDIUM] One unreachable peer drains the listener of another
**Location:** `_lym/plan/07-pinned-forward.md:73`
**Issue:** `drainWhen` drains for good the first time its cause reads true.
With one forward given up, a moment with no farm held ends a listener whose other forward works.

### [MEDIUM] A farm can be told to dial port 0
**Location:** `_lym/plan/07-pinned-forward.md:81`
**Issue:** `ForwardState.Port` is 0 until the first ask succeeds, and `greet` sends the loopback candidate regardless.
`replaceCandidates` in `internal/farmserve/dial.go` stores the list, so the farm cannot redial until a new start.

### [MEDIUM] A relay-started listener may read no toolchain
**Location:** `_lym/plan/10-peer-link-relay.md:67`
**Issue:** D5 has the relay start the listener as a gate call would.
A gate call runs with the operator's PATH, and a forced command runs with what sshd gives it.
`runFarmListen` resolves the toolchain in its own environment, so each run whose toolchain the farm lacks then stays on the hub's machine.

### [MEDIUM] Senders with a farm user are left out
**Location:** `_lym/plan/00-overview.md:62`
**Issue:** D5 says the runner "holds outbound SSH sessions to each sender it serves".
The plan's shared decision excludes a class of senders, and no added entry of the record accepts that.

### [MEDIUM] Readers of the farm machine record are not covered
**Location:** `_lym/plan/08-live-peers.md:99`
**Issue:** `FarmBarLine` draws nothing for a hub with no paired farm machine.
`hubThrottle` applies an earlier farm machine's throttle to the own-user peer's runs, and `connectedRow` shows that peer under the earlier machine.

### [MEDIUM] `lym peer list` keeps the old match rule
**Location:** `_lym/plan/08-live-peers.md:68`
**Issue:** `unlinkedHubPeers` in `internal/peercli/list.go` counts a match whatever the peer's mode.
The hub then has no peer, and the verb meant to name that says nothing.

### [MEDIUM] Card 8 leaves three texts false
**Location:** `_lym/plan/08-live-peers.md:100`
**Issue:** `internal/gatecli/doc.go` says every farm path goes to the chosen peer's destination, and an own-user peer has none.
The `JoinFacts` and `JoinDue` comments and `docs/overview.md` describe pairing with a destination alone.

### [MEDIUM] The peercli import list goes stale
**Location:** `_lym/plan/10-peer-link-relay.md:72`
**Issue:** `pattern/PATTERN-cli-cobra.md` lists the packages `peercli` calls, and four new ones are missing.

### [MEDIUM] Two waits are not described
**Location:** `_lym/plan/12-own-user-links.md:102`
**Issue:** `pattern/PATTERN-daemon-wakeups.md` describes each unbounded wait.
Card 12 adds one, and card 7 falsifies "it gives up after a capped count of such sessions in a row".

### [LOW] The release background understates the setup script
**Location:** `_lym/plan/04-start-word.md:127`
**Issue:** Card 2's script replaces the installed `lym` on every run that finds a difference, not only the first.

### [LOW] Two config texts still promise an install
**Location:** `_lym/plan/04-start-word.md:124`
**Issue:** `internal/gateslot/template.yaml:90` and the `FarmConfig.SSH` comment say lym installs the farm's server at the destination.

### [LOW] A reworded refusal has an unlisted test
**Location:** `_lym/plan/04-start-word.md:118`
**Issue:** `TestListenerLeaserFarm_AFarmOfAnotherPeerThanTheChosenOneIsRefused` requires "lym gate farm start" in the text.

### [LOW] A deleted method may keep a caller
**Location:** `_lym/plan/07-pinned-forward.md:83`
**Issue:** `awaitFarmForward` calls `record.ForwardDestination()`, and neither card 7 nor card 8 says that the call goes.

### [LOW] An offer in own-user mode can move the farm's sshd port
**Location:** `_lym/plan/02-peer-setup-script.md:70`
**Issue:** `runOffer` picks own-user mode ahead of the farm user and checks the login user only in farm-user mode.

### [LOW] The status text names a verb that refuses
**Location:** `_lym/plan/08-live-peers.md:92`
**Issue:** `State.DownReason` says the farm "connects once `lym gate farm start`" runs, which card 8 refuses for an own-user peer.

### [LOW] A revoked sender's dial loop goes on
**Location:** `_lym/plan/12-own-user-links.md:76`
**Issue:** Only the sender's own loop reads `Senders`; a hub's loop ends on `errHubUnlisted` alone.

### [LOW] The key line's lock is unnamed
**Location:** `_lym/plan/11-relay-key-line.md:43`
**Issue:** `pattern/PATTERN-lym-files.md` says the peers directory holds the record and its lock, and the card adds another lock.

### [LOW] A check on the token goes with its subtest
**Location:** `_lym/plan/04-start-word.md:107`
**Issue:** The first subtest of `TestStartScript` checks that the server's command line holds no token.
Card 4 drops the subtest with the fetch, which that check has nothing to do with.

### [NIT] A table row repeats its neighbour
**Location:** `_lym/plan/01-farm-entry.md:125`
**Issue:** `farmModeArgs` never looks at the word after `farm`.

## Rejected

- `internal/gatecli/pair.go` stands at 998 lines against a cap of 1000, so card 3 could pass it: the guard runs at landing only, and card 4 cuts some 300 lines first.
- `refuse-release` loses its run through the built binary with `TestStartScript`: `TestFarmReleaseRecords`' package still tests `RefuseStoredRelease`, and the overview asks that the mode stay, not that it stay tested.
- `sshkit.ForcedCommand` is a second stand-in for ssh: it sits in the shared kit and answers nothing by itself, since it runs the real `lym`.
- `docs/research` files that name the start script lie outside card 4's targets: they are dated reports of what was then so.
- The lens fix that puts `internal/peercli/doc.go` under card 8's Uses: `uses-later-target` refuses it, so F11 leaves it out.
