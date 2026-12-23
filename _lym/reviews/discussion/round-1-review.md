---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:95
    summary: "D3 takes a new key or a new name from the same node id without proof of the recorded key, so any process that can send from a listed node can take over that peer's entry, and D3's stated bound (only someone who can add a node) is false."
    fix: "In D3, replace the two bullets on a new key and a new name. State: a new name is taken only over a connection that proves the recorded key, and the D1 bindings follow it; a new key under a known name is never taken by itself, from the same node id or another, and `lym peer list` names it with `lym peer forget <machine>` as the way forward; a second name with a second key from one node id is a second peer, as two WSL distributions behind one Windows host are. Rewrite the Bound line: whoever can add an untagged node to the operator's tailnet user, and any process that can send from a node already listed there, can join as a new machine, but cannot take a known peer's entry. Repeat that second group in the first bullet's lead under Open risks. In the D3, D4 acceptance bullet, replace the refusal of a known name from another node with the refusal of a known name with an unproven new key, from the same node and from another."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:314
    summary: "D15 says gate runs start again once both machines run the new build, but nothing restarts the peer service of the machine that signs the release, so its old process keeps a link that carries releases alone."
    fix: "Add to D7, beside the restart after an install: a peer service also restarts, under the same wait, when the installed `lym` is another build than the one it runs, whatever put it there. Add to D15: the first deploy of the new build restarts this machine's peer service itself, since the service then running is today's build, which restarts only after its own discovery installed a release; `tools/deploy` runs from the deployed checkout, so its new code does this at the first upgrade. Name the deploy tool's restart in the acceptance criteria for D15 as a Review bullet. Today `tools/deploy/release.go` `startListeners` replaces the farm listeners only, and `lymnet/lymrelease/decide.go` `Decide` installs nothing on a machine that signs with the trusted key. How the deploy restarts a service that runs outside its systemd unit is unverified."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:193
    summary: "D7's swap back has nothing to put back: the operator's side keeps one release, which the install overwrites, the farm user's previous copy is unreadable to the operator, and the copy kept today lies on the sender, whose deploys D7 ends."
    fix: "In D7, after the swap-back sentence, state where the earlier release comes from: an install by the new build first keeps the release it replaces, with its manifest, signature, plugin tar and `lym`, beside the release directory, and the swap back sends that copy. State the first upgrade: today's build does that install and keeps no copy, so a farm whose server then fails is left without one, and `lym peer list` names the failed release and the peer setup script as the way forward, since that script installs the operator's `lym` for the farm user. In the D7 acceptance bullet, say that the swap-back case is a farm that has taken two releases of the new build."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:190
    summary: "After D7's swap back the release share still offers the failed release, and the restored server takes any verified newer release its own record does not refuse, so it takes the failed one again."
    fix: "Add to D7: before it swaps back, the peer service records the failed release's serial as refused on this machine and withdraws it from the release share, and it neither shares nor installs a release up to that serial again until a newer one arrives. Say that `lym peer list` names the failed release. Today only the sender's deploy keeps such a record, and `release-install` writes none that the farm server reads."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:191
    summary: "D7's bound for serving a new release runs while a healthy farm server waits for its active runs, so `release-install` can stop that server and cut runs D8 promises will finish."
    fix: "In D7, replace the condition with: when no farm server answers, or one that holds no run has not taken the release within the bound, the peer service puts it in through `release-install`. State that a server waiting for its active runs is never stopped for a release."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:197
    summary: "D7 restarts the peer service once relayed farm connections have ended, but a farm connection stands between runs; when an end refuses the release and stays up, the service keeps its old build and takes no new connection for good. The criterion tests the end of a run instead."
    fix: "In D7, replace the restart rule with: once no run it relays is active, the peer service closes its farm connections and restarts, and it takes no new run meanwhile. Keep the acceptance bullet's wording of a relayed run, which then matches."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:184
    summary: "D7 does not say what the policy holds for the other peers: today's `lym farm keys` refuses the whole policy when one entry has no key, and with the keys kept foreign logins stay open; nor does it say how a sender admitted by role differs from the hub-less own entry that gets no lease."
    fix: "In D7, state three things. The policy lists the senders this machine farms for with the hubs their links name, and the lease check reads the role and those hubs. Until the farm user's `lym` is the new build, the policy that build reads holds the machine's own entry alone, so that no entry lacks a key and no foreign key is rendered; or, if today's server must serve on meanwhile, the peers' keys stay until then, and D7 states that foreign logins last that long. The loopback limit on the key line also starts only with the new build, since today's `KeyLines` renders no source limit. Mark the machine's own entry as the login's by its name, not by its lack of hubs."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:112
    summary: "Keys are made per peer, yet D4 records nothing about a caller it hands a key, and D11's round returns no key at all, so a name in `--farm-for` or `--trust-orch` found in the same join has no key to bind to and a key handed out may be one nobody keeps."
    fix: "In D4, replace \"The distribution records nothing about such a caller.\" with: the distribution makes and keeps a key for the name the caller gives, under the cap `peerengine.DiscoveryKey` has today, and records nothing else; state what an evicted key costs, that the caller must learn a new one, and that a linked peer's key is never evicted. In D11, add the peer's key for the asker to what the first round returns, say that the peer keeps that key though it records no peer, and say that D1's names bind to it."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:112
    summary: "D4 lets a WSL distribution tell an unproven caller its name and key and nothing more, so D11's first round gets no release key from a WSL farm, and a machine whose only online peer is one pins none and takes no release."
    fix: "In D4, let the answer to an unproven caller also carry the public release key this machine trusts, and add the bound: name, key and release key are public, and the asker pins the release key only by the operator's yes in D11."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:106
    summary: "D4 puts a feed that runs once a minute into the logon task, but the Windows script runs that task's steps once in the foreground and never starts the task, so the feed either goes stale after three minutes or keeps the script from finishing."
    fix: "In D4, say that the feed is a scheduled task of its own, apart from the logon steps, and that the Windows script both registers and starts it, so it runs before the operator's join and after every logon. Say that `lym farm logon` keeps its single run, since `schtasks /run` on it is the documented way to point the ports anew. What Task Scheduler does with a second start of a running task is unverified."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:118
    summary: "On a new WSL machine the join writes the Windows farm script whatever the role, so a machine that only sends gets a farm user, a RAM root, no Windows interop or drives, no swap and no hibernation."
    fix: "In D4, give a WSL machine that joins with `--send` alone a Windows script with the status feed and the discovery port only, and none of the farm's steps. State that adding `--farm-for` later prints the full script as a lacking root step."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:135
    summary: "D5's far side writes a key line, records a peer and may pin a release key with no yes there, and no guard is stated, so an agent on that machine can run the same command directly and skip the terminal and strand refusals of D1."
    fix: "In D5, name the far-side command and its guard: it refuses under a lym strand and outside an SSH login, and the shell guard's peer grant row names it. Extend the Bound to say what stays possible: an agent on the far machine that can log in there over SSH as the operator. Add the refusal under a strand to the verb table named in the D1, D2, D8, D14 acceptance bullet, as a row."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:305
    summary: "D15 derives the role at each read from approved peers, so `forget` or `block` of the only peer makes the machine read as not joined and stops its peer service, and a changed `gate.farm.enabled` flips its sender half."
    fix: "In D15, say that the new build writes the derived role into the record once, at its first read of a record with approved peers and no role, and that the role then changes only by `lym peer join` and `lym peer leave`."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:311
    summary: "D15 lets the first `lym peer join` on an old record take no role flags, but does not say what the inherited limits per hub, the summed pool and the approved senders become, so the join either hides a limit no flag names or widens the machine's reach unshown."
    fix: "In D15, state the result of that join: `--farm-for` becomes the named list of the peers served today, now for every hub each peer's link names, the pool keeps its count, and `--send` stays as derived. Say that the join shows this role, the hub limit it ends and the pool before the yes."
  - id: F15
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:205
    summary: "D8 drops a blocked machine's entry, and D4 tells a caller with an unheld key only name and key, so on a WSL farm a blocked sender cannot learn of the block, though the live trial requires its refusal to name it."
    fix: "In D8, add: a machine that proves a blocked key is told that it is blocked, and nothing else, behind a port proxy too. In D4, name that as the exception to \"nothing more\"."
  - id: F16
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:320
    summary: "D15's one step for a pair joined over SSH alone leaves a farm-user farm on today's server, since a hand-installed `lym` that matches no held release is not shared and today's entry starts no server without a hub's pairing."
    fix: "In D15, add for a farm whose server runs as the farm user: the operator also runs the peer setup script, which installs the operator's `lym` for the farm user, and the join and `lym peer list` name it as lacking while the farm user's `lym` is another build and no release brings it."
  - id: F17
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:233
    summary: "D10 says the Slack relay's `lym approve` stays as it is, but every link now carries mail and creel keeps the first copy of a message, so a machine trusted over Slack loses that trust once it also links by itself."
    fix: "In D10, replace the relay sentence with what happens to such a machine: its mail arrives over the link and is stamped `untrusted` until the operator names it with `--trust-orch`, since the relay's approval is not bound to the link's key, and the join lists the Slack-approved machines it finds so the operator can name them. Say that mail the relay carries keeps today's stamp."
  - id: F18
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:381
    summary: "The record rests on an order the board does not hold: `machine-start-fa-followup-a9db22` changes verbs this design removes and stands unstarted, and this task's entry has no dependency on `farm-faults-are-infra-faults`, which the Notes say lands first."
    fix: "The run's parent decides two things. First, whether `machine-start-fa-followup-a9db22` is dropped, or runs before this work for its use until then: D2, D7 and D14 replace all it asks for. Second, whether the tasks split from this design depend on `farm-faults-are-infra-faults`, as D15 and the Notes assume. With the answers recorded, the second Open-risks bullet goes."
  - id: F19
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:206
    summary: "D8 says a machine is learned anew after `--remove` or `forget`, which holds only on a tailnet, and no Decision says what a rename, block or forget does to an SSH peer's `authorized_keys` line, which names the peer."
    fix: "In D8, add: `block` and `forget` remove the machine's key line, and a machine linked over SSH comes back only by a new `lym peer join --ssh`. In D3, add to the rename rule that the key line is rewritten under the new name."
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:46
    summary: "D1 does not say whether a later `--farm-for <machine>` or `--trust-orch <machine>` replaces the list or adds to it, nor what the farm half is once the last named machine is forgotten."
    fix: "In D1, say that each of the two flags replaces its whole list, and that the join shows the names it drops before the yes. In D8, say that forgetting or blocking the last machine `--farm-for` names drops the farm half, as `--farm-for none` does."
  - id: F21
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:173
    summary: "A farm server reloads its stored pairings at each start and dials their TCP addresses, which D6 and the first Constraint rule out, and the record does not say they go."
    fix: "In D6, add to the sentence on what this replaces: the new farm server removes the pairings an earlier build stored and dials none of their addresses."
  - id: F22
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:259
    summary: "D12's way forward `lym config gate --unset <key>` names no layer, though the four keys are machine keys that `lym gate farm pair` writes to the machine file."
    fix: "In D12, change the way forward to name the layer that holds the key, `lym config gate --layer machine --unset <key>` for the machine file, as the warning for the retired `gate.farm.slots` does."
  - id: F23
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:278
    summary: "D13 leaves the swap probe to the server inside the unit, whose refusal the start does not show, so a user manager without the memory controller gives a start that reports success and a server that is not there."
    fix: "In D13, add: the probe before the unit starts checks that the user manager holds the memory controller, and refuses while swap is on and it does not, naming the way forward of the third bullet."
  - id: F24
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:283
    summary: "D13 says the limit keeps a run's files off the disk, but hibernation writes memory to disk whatever the cgroup's swap limit is, a case the old refusal of swap shut out."
    fix: "In D13's Bound, add that a laptop that hibernates writes the RAM root to disk with the rest of its memory, which the limit does not stop, and add that sentence to what the D13 Review bullet asks `docs/gate-farm.md` to say. That hibernation ignores the cgroup limit is unverified here; cite the kernel's documentation or state it as the assumed case."
  - id: F25
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:438
    summary: "The live trial's check that `memory.swap.current` reads 0 proves nothing about D13, since it also reads 0 with no limit while memory is not short."
    fix: "In the D13 live-trial bullet, ask first for the server's cgroup to hold `memory.swap.max` 0 while `/proc/swaps` lists the swap file, and keep the `memory.swap.current` reading as the second figure."
  - id: F26
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:443
    summary: "The new text of `PATTERN-peer-join` drops the rule that farm keys come only through sshd's `AuthorizedKeysCommand`, though D7 keeps that route and no Decision says the rule goes."
    fix: "Replace the entry's new text with one that keeps the rule within the 280-character cap: \"Joining a peer: only the operator's `lym peer join` at a terminal, with a role; a peer's key comes only from the operator's own untagged tailnet nodes or SSH login, and every connection proves it; release key pinned only in a join; farm-user keys only via `AuthorizedKeysCommand`. (test)\""
---

# Discussion review, round 1

The design answers the board entry: one verb, a role, both kinds of link, and a live trial that covers the entry's Done-when.
Three mechanisms do not work as written: what a tailnet address proves, the signing machine's upgrade, and the farm's swap back.

No test, gate or build was run.
The findings rest on the record, the code and the board entries.

### [BLOCKING] An unproven key or name can take over a known peer

**Location:** `_lym/discussion/decision-record.md:95`

**Issue:** `Admits` in `lymnet/tailnet/status.go` checks the address alone, and Tailscale proves the node, not the process on it.
Another account on Neve, or a container that leaves through its address, can dial Septim as `neve` with a new key.
The node id matches, so D3 takes the key.
A new name moves the entry too, with what `--farm-for` and `--trust-orch` bound to it.
Two WSL distributions behind one Windows host share a node id, so the second would rename the first.

### [BLOCKING] The signing machine's peer service never moves to the new build

**Location:** `_lym/discussion/decision-record.md:314`

**Issue:** `runPeerServiceMode` in `lymnet/farmserve/peerservice.go` restarts only after its own discovery installed a release.
A machine that signs with the trusted key installs none, and the deploy tool replaces only the farm listeners.
The release reaches the other machine, but the signer's old service has no key proof, so D15 gives the link releases alone.
The live trial's first bullet then fails.

### [BLOCKING] The swap back has no release to put back

**Location:** `_lym/discussion/decision-record.md:193`

**Issue:** `release-install` needs a whole signed release on its stdin.
`Install` in `lymnet/lymrelease/install.go` overwrites the stored release and renames the new `lym` over the old.
The farm user's previous copy lies in an install directory of mode 0700, and the login has no word that restores it.
The kept copy of today lies on the sender.

### [MEDIUM] The release share undoes the swap back

**Location:** `_lym/discussion/decision-record.md:190`

**Issue:** `RunPeerService` shares the operator's release at every sync.
`sharedOffer` in `lymnet/farmserve/sharedrelease.go` takes any verified release above the stored serial that is not refused.
The login's install records no refusal, so the restored server takes the failed release again.

### [MEDIUM] The fallback install can cut a healthy server's runs

**Location:** `_lym/discussion/decision-record.md:191`

**Issue:** `await` in `lymnet/farmserve/update.go` waits for active runs with no time limit.
A run longer than D7's bound makes that server look failed, and `release-install` stops it.

### [MEDIUM] The restart waits for a connection that stands

**Location:** `_lym/discussion/decision-record.md:197`

**Issue:** A farm connection lasts between runs.
It ends when an end restarts on the new build, but an end that refuses the release stays up.
The peer service then never restarts, and it takes no new connection meanwhile.

### [MEDIUM] The policy's other entries are undefined

**Location:** `_lym/discussion/decision-record.md:184`

**Issue:** `KeyLines` in `lymnet/peerengine/policy.go` refuses the whole policy when one entry has no key.
Dropping the peers' keys but not their entries therefore shuts out the loopback login too.
Keeping the keys leaves the foreign logins D7 says are gone.
A sender under `--farm-for all` also has no accepted hubs, the same shape as the entry D7 gives no lease.

### [MEDIUM] A name found in the join has no key to bind to

**Location:** `_lym/discussion/decision-record.md:112`

**Issue:** `DiscoveryKey` makes a key per peer name, stores it and evicts old ones past a cap.
D4 says nothing is recorded, and D11's round fetches name, node and release key only.

### [MEDIUM] A WSL farm never names its release key to a joining machine

**Location:** `_lym/discussion/decision-record.md:112`

**Issue:** The asker in D11's round holds no key the distribution knows, so D4 withholds the release key D11 needs.
A later join meets the same answer.

### [MEDIUM] The status feed does not fit the logon task

**Location:** `_lym/discussion/decision-record.md:106`

**Issue:** `windowsSetupScript` registers the task without starting it, and runs its steps once in the foreground as step 6.
A loop there keeps the later steps from running, and no loop leaves the feed stale before the operator's join.

### [MEDIUM] A WSL machine that only sends is made a farm

**Location:** `_lym/discussion/decision-record.md:118`

**Issue:** The script D4 hands every new WSL machine makes the farm user and RAM root and turns off interop, drives, swap and hibernation.
D2 says a send-only machine runs no farm server.

### [MEDIUM] The far half of `--ssh` has no guard

**Location:** `_lym/discussion/decision-record.md:135`

**Issue:** Steps 2 and 3 run a lym command on the far machine that admits a peer.
The shell guard's row matches named verbs only, and the Bound covers only an agent that holds the SSH login.

### [MEDIUM] The derived role follows the peer list

**Location:** `_lym/discussion/decision-record.md:305`

**Issue:** Forgetting the only peer empties the list that made the record read as joined.
D1 then stops the peer service, though the operator removed one peer and did not leave.

### [MEDIUM] The first join on an old record is undefined

**Location:** `_lym/discussion/decision-record.md:311`

**Issue:** D15 limits a farm to the hubs it accepted, and D1's role has no form for a hub.
D1 also says a later join changes only what its flags name, and here none are named.

### [MEDIUM] A block is invisible to a sender on a WSL farm

**Location:** `_lym/discussion/decision-record.md:205`

**Issue:** The sender sees the same answer from a farm that blocked it as any unknown caller does.
Septim is such a farm, and the trial's D8 bullet asks for a refusal that names the block.

### [MEDIUM] A pair joined over SSH alone keeps today's farm server

**Location:** `_lym/discussion/decision-record.md:320`

**Issue:** `Share` in `lymnet/lymrelease/share.go` shares nothing when the installed `lym` matches no held release.
Today's `startForPeer` in `lymnet/farmserve/entry.go` needs a pairing, so the farm's own service cannot start that server.

### [MEDIUM] A machine trusted over Slack loses its trust by linking

**Location:** `_lym/discussion/decision-record.md:233`

**Issue:** `DeliverMachine` in `internal/creelengine/machineinbound.go` answers a repeated message with the copy it holds.
A message that comes over the link first is stamped `untrusted`, and the relay's later copy changes nothing.

### [MEDIUM] The board does not hold the order the record assumes

**Location:** `_lym/discussion/decision-record.md:381`

**Issue:** `machine-start-fa-followup-a9db22` is unstarted and depends on `farm-faults-are-infra-faults`.
This task's own entry has no dependency on either.
The first Open-risks question needs no ruling now: the board entry keeps it for the operator and tells the design to assume the answer.

### [LOW] SSH peers are missing from D8 and the rename rule

**Location:** `_lym/discussion/decision-record.md:206`

**Issue:** Nothing learns an SSH peer by itself, and its key line runs `lym peer link <machine>` under the name it had.

### [LOW] Later joins and emptied lists are unsaid

**Location:** `_lym/discussion/decision-record.md:46`

**Issue:** An added name could silently drop the trust D15 kept, and an emptied `--farm-for` list leaves a server that serves no one.

### [LOW] Stored pairings still hold addresses to dial

**Location:** `_lym/discussion/decision-record.md:173`

**Issue:** `loadPairings` in `lymnet/farmserve/pairings.go` reloads each peer's pairings, with their candidate addresses, at every start.

### [LOW] The way forward for the retired keys misses their file

**Location:** `_lym/discussion/decision-record.md:259`

**Issue:** `internal/gateslot/config.go` lists all four keys as machine keys, so an unset without a layer can leave the warning standing.

### [LOW] A swap refusal inside the unit goes unseen

**Location:** `_lym/discussion/decision-record.md:278`

**Issue:** The comment on `OwnUserServer` in `lymnet/farmserve/unitstarts.go` says the unit's start would not show a probe's refusal.
D13 moves the swap part of that probe into the unit.

### [LOW] Hibernation writes the RAM root to disk

**Location:** `_lym/discussion/decision-record.md:283`

**Issue:** The Windows script turns hibernation off for this reason, and D13 opens laptops with swap without naming the case.

### [LOW] The swap figure does not reach the changed path

**Location:** `_lym/discussion/decision-record.md:438`

**Issue:** A server whose limit was never set also shows no swap in use on a machine with free memory.

### [LOW] The new PATTERN text loses the farm-key rule

**Location:** `_lym/discussion/decision-record.md:443`

**Issue:** Today's entry ends with "farm keys only via sshd's `AuthorizedKeysCommand`".
D7 still renders the farm user's key through `lym farm keys`, so the rule holds and its text should stay.

## Rejected

- interactions F1, in part: a peer service that never restarts in the normal path.
  Listeners and farm servers restart on the new build and end their connections; F6 keeps the case where one refuses it.
- interactions F6, in part: a separate rule for a peer linked both ways whose key changes.
  F1's fix ends the unproven key change that caused the clash; the key line's name is kept in F19.
