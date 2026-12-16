---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: "internal/gatecli/farmroute.go#listenerLeaser.Farm"
    summary: "A connected farm that is not the call's chosen peer still receives the hub's tier runs, so a sender revoke or a changed gate.farm.peers does not stop code reaching the old farm."
    fix: "Make the call's chosen peer name reach listenerLeaser and have Farm() return an error naming both machines and the way forward when record.Farms[0].Machine is not that peer. Apply the same comparison in startFarmOverSSH (internal/gatecli/farmssh.go, the 'is connected, so nothing was started' return) and make the listener drain when the chosen peer changes under the direct transport too (a chosen-peer fact in farmcore.DrainFacts, set in gatecli/farm.go listenerDrainCause). Unverified: that Farm.Machine, the farm server's own machine name set in cmd/lym/farm.go, always equals the name the sender approved. Establish that first; if it can differ, compare an identity both sides record instead. The tier1 rig runs its farm on the sender's own machine, whose name ChoosePeer skips, so the rig needs a farm machine name of its own. Add a tier1 step or row where farm A is connected, B is chosen and the run does not reach A."
    origin: "lens:code-scope"
  - id: F2
    severity: BLOCKING
    class: design
    location: "internal/gatecli/pair.go:209"
    summary: "A hub barred because its listed peers are unapproved takes the machine's one paired farm, writes it to gate.farm.ssh, and that unlisted machine then counts as its first peer."
    fix: "In runFarmPair call pairedFarmDestination only when the choice is farmcore.PeerNoneApproved and cfg.Farm.Peers is empty. Apply the same condition to joinFarmInBackground's MachinePaired (internal/gatecli/farmssh.go), so a hub that names peers is joined only on a chosen peer. Add a row to a broad test: gate.farm.peers names an unapproved machine while another approved farm is paired, and pair writes no gate.farm.ssh. Unverified that the row fails once the condition is removed."
    origin: "lens:code-correctness"
  - id: F3
    severity: BLOCKING
    class: design
    location: "internal/peerengine/policy.go#writePolicy"
    summary: "On a farm-user machine that ran serve on --own-user, revoke, serve off and approve never rewrite the farm policy file, so the farm-user server keeps serving a revoked peer."
    fix: "In writePolicy write the policy file whenever farmUser is true and the policy directory exists, whatever record.Mode says. Return PolicyInRecord only when farmUser is false and Mode is own-user, and keep PolicyAwaitsSetup for a farm-user machine with no directory and a Mode other than own-user. Add a row to TestPolicyFileFollowsEveryChange: a farm-user machine sets own-user mode, then revokes a peer and serves off, and the policy file shows both."
    origin: "lens:code-correctness"
  - id: F4
    severity: BLOCKING
    class: design
    location: "internal/farmserve/ramroot.go#ramRoot.sweep"
    summary: "A tree store an earlier build left at trees/<hub> makes treeStoreItems fail with ENOTDIR, which stops every trim until the RAM root is remounted."
    fix: "In ramRoot.sweep, which keeps the trees directory across starts, remove each directory directly under it that holds the earlier layout: a store's own .git entry or its lymdirs.FarmTreeListName file (both lie in the store directory, see treestore.go). A peer directory holds neither. Add an assertion to the existing sweep or trim test with a leftover old store beside a <peer>/<hub> store: cacheItems returns no error. Unverified that the existing test can host it."
    origin: "lens:code-affected-set"
  - id: F5
    severity: BLOCKING
    class: design
    location: "internal/gatecli/farm_test.go#writeSenderRecord"
    summary: "PATTERN-test-stand-ins: tests hand-write peerengine's record and policy file instead of using peerengine's writers."
    fix: "Write the records through peerengine.MakeOffer and peerengine.Approve with a releasekit key (as internal/peercli/cli_test.go sets up), and policies through Approve and SetServing with a FarmUser approval and a Dirs.PolicyFile in the test's directory. This covers writeSenderRecord, farmkit.PolicyFile, farmkit.WritePolicy and ProbeFlags (internal/testkit/farmkit/probes.go), kitPolicy in internal/farmserve/connection_test.go and options in serve_test.go. Replace TestChoosePeerFarm's hand-written 'not json' record with a record made unreadable (permissions through permkit.Chmod), since malformed content belongs to peerengine's tests. The plan card directs writeSenderRecord; the constraint wins. Unverified: whether permkit works for this case."
    origin: "lens:code-affected-set"
  - id: F6
    severity: BLOCKING
    class: consistency
    location: "internal/farmserve/connection.go#connection.reportQueue"
    summary: "PATTERN-daemon-wakeups: the new per-connection policy recheck is an unbounded wait at a fixed interval that never backs off while idle, and the pattern's list of unbounded waits lacks it."
    fix: "Wake the loop on an internal/fswatch event on the policy file, double the timer from the recheck interval to one minute while the refusal and slots are unchanged, reset it on an event or a change, never wake twice within a second, and add the loop to the 'What counts' list in pattern/PATTERN-daemon-wakeups.md. Unverified: the fswatch API was not read, and the policy directory may not exist yet, so the timer must still cover that case."
    origin: "lens:code-affected-set"
  - id: F7
    severity: MEDIUM
    class: design
    location: "internal/farmserve/connection.go#connection.answerLease"
    summary: "Re-admission discards the new share, so a request queued under cap 4 and granted after the cap is lowered to 1 still holds up to 4 slots."
    fix: "In answerLease keep the share c.admit() returns. When share.slots is below answer.Slots, release the grant and hand the request to c.queueLease(request, run) again, which clips it to the new cap, then return without answering. Add a row to the farmserve tests for a cap lowered while a request waits."
    origin: "lens:code-correctness"
  - id: F8
    severity: MEDIUM
    class: design
    location: "internal/gateslot/chooser.go#Placement.farmWait"
    summary: "When other peers hold every slot the report says 0 slots and lists no holder, newSlotQueue clamps 0 to 1, and the busy farm is weighed as free."
    fix: "In farmWait treat report.Slots == 0 as a farm with no slot this peer can take: return a wait larger than any local wait, so an auto call runs here. Check the other newSlotQueue(report.Slots) caller in the same file the same way. Add a chooser row with Slots 0 and no holders. Unverified: whether a call pinned to the farm reads this wait."
    origin: "lens:code-correctness"
  - id: F9
    severity: MEDIUM
    class: design
    location: "internal/gatecli/pair.go:222"
    summary: "pair --ssh is silently replaced by the chosen peer's destination, so the user check, setup script, probe and start hit another machine while the unchecked --ssh value is written to gate.farm.ssh."
    fix: "In runFarmPair, when the --ssh flag was given, do not substitute the chosen peer's destination: keep cfg.Farm.SSH as the flag's value for resolveSSHTarget, the setup script and the probe. When the chosen peer's destination differs from it (compare through farmcore.ParseDestination), start nothing and print a way forward naming gate.farm.peers' order. startFarmOverSSH chooses again, so it must not be called in that case."
    origin: "lens:code-correctness"
  - id: F10
    severity: MEDIUM
    class: design
    location: "internal/gatecli/farmpeer.go#peerCause"
    summary: "The PeerUnreachable way forward fails when followed: lym peer offer lacks its required machine argument, and re-approving without --hubs and --slots wipes what this machine accepts from that peer."
    fix: "Word it as 'lym peer offer <this machine> --ssh ssh://lymfarm@<host>:<port>' on that peer, then 'lym peer approve <peer> --offer <token> --hubs <the origins this machine already accepts from it> --slots <its cap>' here. resolvePeer reads the record, so the choice or peerCause's caller can supply this machine's name, hubs and cap."
    origin: "lens:code-correctness"
  - id: F11
    severity: MEDIUM
    class: scope
    location: "internal/gatecli/farmpeerlink_integration_linux_test.go#stayWhenPeerIsAtItsCap"
    summary: "No test makes the server refuse or hold a lease: the cap and serving-off steps are decided on the sender from the report, and answerLease's re-admission after a revoke has no test."
    fix: "While the held run owns the peer's one slot, add a call pinned with --host farm and assert the listener's record shows one holder and one queued request before releasing the first, then that both finish. Add to the farmserve tier0 tests a request queued before the policy turns serving off and granted after, asserting it is answered with the refusal and the slot released. Unverified: that a pinned call queues on the farm instead of staying here, and that each assertion fails once its enforcement is removed."
    origin: handler
  - id: F12
    severity: MEDIUM
    class: consistency
    location: "docs/gate-farm.md:108"
    summary: "The doc still names the start log /var/lib/lymfarm/start-<hub>.log at lines 108 and 517, but it now lies in a directory per peer."
    fix: "Write /var/lib/lymfarm/<peer>/start-<hub>.log at both places, and in internal/lymdirs/dirs.go say at FarmStartScriptPrefix that the script lies in the peer's directory under the install directory."
    origin: "lens:code-affected-set"
  - id: F13
    severity: LOW
    class: consistency
    location: "docs/gate-farm.md:245"
    summary: "The SSH transport passage still says the listener keeps a session to gate.farm.ssh, which the chosen peer's destination now replaces."
    fix: "Say the listener keeps the session to the hub's chosen peer, and in the setup walkthrough near the top say that pair starts no server until the peer approvals exist."
    origin: "lens:code-affected-set"
  - id: F14
    severity: LOW
    class: consistency
    location: "internal/hubview/gateruns.go:53"
    summary: "The hub view now shows this peer's cap as the farm's slot count and hides other peers' holders, while its comment and docs/hub-view.md still promise the farm's."
    fix: "Change the farmQueue.Slots comment to 'the slots this hub's peer can take now' and word the farm tile in docs/hub-view.md as the slots and holders of this hub's peer."
    origin: "lens:code-affected-set"
  - id: F15
    severity: LOW
    class: consistency
    location: "internal/lymdirs/dirs.go:27"
    summary: "The credential directory's comment and PATTERN-lym-files omit the per-peer private keys, and the pattern's state directory list omits peers."
    fix: "Add the per-peer SSH keys to the CredentialDirName comment and to the credential directory bullet of pattern/PATTERN-lym-files.md, and add a bullet for lymdirs.PeersDirName under Machine-wide state."
    origin: "lens:code-affected-set"
  - id: F16
    severity: LOW
    class: design
    location: "internal/peercli/verbs.go#runOffer"
    summary: "offer accepts --ssh lymfarm@host:2222, which lym reads as port 2222 and OpenSSH reads as a host name, so the chosen destination replaces a working gate.farm.ssh with one that fails."
    fix: "In runOffer refuse a destination with a port and no ssh:// prefix, and one gateslot.CheckFarmSSH refuses, naming --ssh ssh://lymfarm@<host>:<port>."
    origin: "lens:code-correctness"
  - id: F17
    severity: LOW
    class: design
    location: "internal/farmserve/peers.go#connection.queueReport"
    summary: "A refused peer has a zero share, so its report carries the farm's uncapped slot count."
    fix: "When refusal is not empty set report.Slots to 0 in queueReport. The listener's Farm() already errors on a refusal; the hub view then shows 0 slots."
    origin: "lens:code-correctness"
  - id: F18
    severity: LOW
    class: design
    location: "internal/farmcore/peers.go#ChoosePeer"
    summary: "With gate.farm.peers naming only this machine the cause reads 'names , which this machine approves no peer of' and offers a step that changes nothing."
    fix: "In peerCause (internal/gatecli/farmpeer.go), for PeerUnlisted with an empty Unapproved, say gate.farm.peers names no machine but this one and name adding another peer to it from the prime as the operator's or hub orch's step."
    origin: "lens:code-correctness"
  - id: F19
    severity: LOW
    class: design
    location: "internal/peerengine/record.go#Approve"
    summary: "Approving a revoked peer again keeps its Revoked entry, so lym peer list shows it both as approved and as revoked."
    fix: "In runList (internal/peercli/list.go) skip a Revoked entry whose name is among record.Peers. Keep the record entry, which holds its ports back until the setup script reruns."
    origin: "lens:code-correctness"
  - id: F20
    severity: LOW
    class: consistency
    location: "internal/peercli/verbs.go#destinationParts"
    summary: "peercli parses destinations a second way, so list calls gate.farm.ssh matched when several entries match and the sender bars, and it prints [[::1]]:22 for a bare IPv6 host."
    fix: "Delete destinationParts and use farmcore.ParseDestination in runOffer and unlinkedHubPeers. In unlinkedHubPeers also report a gate.farm.ssh that several peers match while gate.farm.peers is empty. Add farmcore to the peercli line in pattern/PATTERN-cli-cobra.md."
    origin: handler
  - id: F21
    severity: LOW
    class: consistency
    location: "cmd/lym/sandbox_coverage_test.go:73"
    summary: "The peer exclusion's reason is false: no verb rewrites gate.farm.peers and serve opens no SSH link."
    fix: "Say: offer and approve write per-user peer keys, approve, revoke and serve rewrite the per-user peer record and the farm policy file, none of which a sandbox scenario may do; exercised by internal/peercli's own tests instead."
    origin: handler
  - id: F22
    severity: LOW
    class: design
    location: "internal/shellguard/rows.go#peerGrantCommandPattern"
    summary: "A flag between serve and on, as in lym peer serve --envelope on, passes the grant deny."
    fix: "Allow argument words between serve and on, as the pattern allows them between peer and the verb, and add that spelling to TestRows_PatternsDenyAndAllow. Regenerate the settings golden."
    origin: handler
  - id: F23
    severity: LOW
    class: design
    location: "internal/gatecli/farmssh.go#startFarmOverSSH"
    summary: "The prime's raw origin URL goes into the pairing, so a URL holding a user and token is sent to the farm, stored there and printed in refusals."
    fix: "Strip the userinfo from an http or https origin before newFarmPairing, and strip it the same way in cleanOrigins (internal/peerengine/record.go), so the two still compare equal. Leave the scp form git@host:path as it is."
    origin: handler
  - id: F24
    severity: LOW
    class: consistency
    location: "internal/farmcore/peers_test.go#TestParseDestination"
    summary: "Redundant helper test: TestChoosePeer already drives the default port and the named port through the public choice."
    fix: "Delete TestParseDestination; TestChoosePeer's rows TheMatchAloneIsChosenWithTheListUnset and TheMatchOfTheHubSSHCountsAsTheFirstPeer cover it."
    origin: handler
  - id: F25
    severity: NIT
    class: design
    location: "internal/gatecli/farmpeer.go#peerCause"
    summary: "A failure to read this machine's name is printed as 'the peer record cannot be read'."
    fix: "Word the cause 'the hub's peer cannot be resolved: <error>', which fits both failures."
    origin: "lens:code-correctness"
---

The verdict is BLOCKING.
The sender's routing does not hold D1's revoke or D3's bound (F1, F2), one machine mode leaves a revoke without effect on the server (F3), an upgraded farm stops trimming (F4), and two listed constraints are broken (F5, F6).

Nothing was built or run for this round; every finding is read from the code.

### [BLOCKING] A farm other than the chosen peer still takes the hub's runs

**Location:** `internal/gatecli/farmroute.go#listenerLeaser.Farm`

**Issue:** `Farm()` returns whatever `record.Farms[0]` holds, and `farmBar` checks only that some peer is chosen.
Under the direct transport `farmForwardDestination` is empty, so `ListenerDrain` sees no change, and `startFarmOverSSH` reports the old farm as connected.
After a sender revoke of A with B chosen, A keeps the token, dials the listener and receives the tree.

### [BLOCKING] A barred hub is given an unlisted farm as gate.farm.ssh

**Location:** `internal/gatecli/pair.go:209`

**Issue:** any barred choice reaches `pairedFarmDestination`, and line 251 writes its result to `gate.farm.ssh`, which a background join does with no operator step.
With `gate.farm.peers` naming an unapproved machine and another approved farm paired, the paired farm becomes the first candidate and takes the hub's code.
Card 9 allows the paired destination only for a hub with no approved peer.

### [BLOCKING] Own-user mode freezes the farm policy file

**Location:** `internal/peerengine/policy.go#writePolicy`

**Issue:** `record.Mode == ModeOwnUser` returns `PolicyInRecord` even when `farmUser` is true, and no verb resets the mode.
The farm-user server keeps reading the old approvals with serving on, and the CLI says nothing.

### [BLOCKING] A store from an earlier build stops every trim

**Location:** `internal/farmserve/ramroot.go#ramRoot.sweep`

**Issue:** the sweep keeps `trees/`, and `treeStoreItems` now reads `trees/<hub>` as a peer and each entry inside the store as a hub.
For a plain file, `os.Stat(<file>/<list name>)` returns ENOTDIR, which is not `fs.ErrNotExist`, so `cacheItems` fails and no trim runs.
Card 7 says these entries age out through the trim.

### [BLOCKING] Tests stand in for peerengine's record and policy

**Location:** `internal/gatecli/farm_test.go#writeSenderRecord`

**Issue:** `PATTERN-test-stand-ins` requires another module's records to be written by its own writer, and a kit to hold no stand-in.
`writeSenderRecord`, the `farmkit` policy writers, `kitPolicy` and `options` hand-build them, and `TestChoosePeerFarm` hand-writes a malformed one.
The plan card asks for the first; the constraint wins.

### [BLOCKING] The policy recheck never backs off

**Location:** `internal/farmserve/connection.go#connection.reportQueue`

**Issue:** `PATTERN-daemon-wakeups` says an unbounded wait backs off while idle, and this one rereads the policy at a fixed interval for the life of the connection.
It spawns nothing, and the pattern lists some fixed-period loops, but this loop is not among them.

### [MEDIUM] A lowered cap does not reach a queued request

**Location:** `internal/farmserve/connection.go#connection.answerLease`

**Issue:** `answerLease` reads the policy again and uses only the refusal; the grant keeps the slot count clipped to the old cap.

### [MEDIUM] A fully busy farm is weighed as free

**Location:** `internal/gateslot/chooser.go#Placement.farmWait`

**Issue:** the per-peer report gives 0 slots with no holders, and `newSlotQueue` raises 0 to 1, so the expected wait is 0 and the run queues on the farm.

### [MEDIUM] pair --ssh is overridden by the peer choice

**Location:** `internal/gatecli/pair.go:222`

**Issue:** `choosePeerFarm` overwrites the flag's destination, and line 251 still writes the flag's value, which never passed the login-user check.

### [MEDIUM] The PeerUnreachable way forward does not work

**Location:** `internal/gatecli/farmpeer.go#peerCause`

**Issue:** `lym peer offer --ssh …` is refused without a machine argument, and the re-approval it asks for replaces the accepted hubs with none and the cap with 1.

### [MEDIUM] The server's enforcement of the link is not tested

**Location:** `internal/gatecli/farmpeerlink_integration_linux_test.go#stayWhenPeerIsAtItsCap`

**Issue:** the acceptance criterion asks that a peer over its cap or with serving off takes no new lease, but both steps stay local from the sender's reading of the report, and would pass with no server enforcement.
The tier0 scheduler row covers the cap inside the scheduler alone, and nothing covers the re-admission of a queued grant.

### [MEDIUM] The documented start log path is stale

**Location:** `docs/gate-farm.md:108`

**Issue:** `farmStartScriptPath` puts the script and its log in a directory per peer; the doc and the `lymdirs` comment do not.

### [LOW] The SSH transport passage names gate.farm.ssh

**Location:** `docs/gate-farm.md:245`

**Issue:** the forward goes to the chosen peer's destination, and card 9 asks for such passages to be replaced.

### [LOW] The hub view's slot wording is stale

**Location:** `internal/hubview/gateruns.go:53`

**Issue:** the mirrored report now holds one peer's slots and holders.

### [LOW] Peer keys and the peers directory are missing from the lists

**Location:** `internal/lymdirs/dirs.go:27`

**Issue:** the comment and the pattern's background file enumerate what these directories hold and were not extended.

### [LOW] offer accepts a destination ssh cannot use

**Location:** `internal/peercli/verbs.go#runOffer`

**Issue:** a port without `ssh://` passes `runOffer` and `ParseDestination`, and matches `gate.farm.ssh` by user, host and port.

### [LOW] A refused peer sees the whole farm's slot count

**Location:** `internal/farmserve/peers.go#connection.queueReport`

**Issue:** D4 has the server report the peer's cap, not its whole pool, and the cap is applied only to an admitted peer.

### [LOW] Empty name list in the unlisted cause

**Location:** `internal/farmcore/peers.go#ChoosePeer`

**Issue:** the machine's own name is skipped and not recorded as unapproved, so the bar carries no name.

### [LOW] A re-approved peer is listed twice

**Location:** `internal/peerengine/record.go#Approve`

**Issue:** `runList` prints every `Revoked` entry beside `Peers`.

### [LOW] A second destination parser disagrees with the sender

**Location:** `internal/peercli/verbs.go#destinationParts`

**Issue:** `list` accepts any match of `gate.farm.ssh`, while the sender needs exactly one when `gate.farm.peers` is empty.

### [LOW] The sandbox exclusion gives a false reason

**Location:** `cmd/lym/sandbox_coverage_test.go:73`

**Issue:** no peer verb writes `gate.farm.peers` or opens an SSH link.

### [LOW] serve with a flag before on passes the guard

**Location:** `internal/shellguard/rows.go#peerGrantCommandPattern`

**Issue:** the pattern needs `serve` and `on` adjacent. The tent and strand checks still refuse the verb.

### [LOW] Credentials in an origin URL travel with the pairing

**Location:** `internal/gatecli/farmssh.go#startFarmOverSSH`

**Issue:** `fabricengine.HubOriginURL` returns the remote URL unchanged.

### [LOW] TestParseDestination duplicates TestChoosePeer

**Location:** `internal/farmcore/peers_test.go#TestParseDestination`

**Issue:** the rubric's test economy rule names a per-helper test the public surface already covers.

### [NIT] Wrong subject in the record error cause

**Location:** `internal/gatecli/farmpeer.go#peerCause`

**Issue:** `resolvePeer` fails on the machine name too, and both failures read as a record failure.

## Rejected

- Policy written before the record (lens F14): the next verb rewrites the whole policy from the record, so the gap does not persist past one verb.
- A peer named `x.json` matching the earlier-build glob (lens F16): a contrived name whose only effect is a warning.
- A malformed policy file reported as unapproved (lens F12): the offered re-approval rewrites the whole file, which repairs it, and the cause is logged.
- No test of a gatecli-written pairing admitted by a server: both sides take the name from `machinename.Name` and compare the origin as written, and a mismatch refuses the run rather than sending it anywhere.
- Approval ways forward that omit `--hubs`: following them reaches the origin refusal, whose command is complete, and the plan card words them so.
