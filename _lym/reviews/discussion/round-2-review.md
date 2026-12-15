---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    origin: lens:bound-breaker
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:105
    summary: "D5's farm-user key line `restrict,port-forwarding` plus the forced command `lym farm entry <peer>` does not confine a login to that command: a client running `ssh -N -R <port>:...` opens no session channel, so the forced command never runs while sshd still grants a remote forward on any loopback port of the farm machine (sshd(8), command= entry: it 'applies to shell, command or subsystem execution' and 'the client may specify TCP and/or X11 forwarding unless they are explicitly prohibited'). So any approved peer, and a revoked peer until the peer setup script reruns, can squat the loopback port another sender's `gate.farm.transport: ssh` forward uses, and D1's Bound (line 48) that a revoked peer 'reaches only its forced command' and D5's Bound (lines 128-129) that a login 'gets back only the remote forward its transport uses' are false. The bound also rests on an sshd setting (`AllowTcpForwarding remote`) that the sender's farm setup script, which D5 says keeps its other steps, rewrites whole in its sshd step (internal/gatecli/farmssh.go:266), and nothing keeps several senders' forward ports apart on one farm user's loopback (internal/gatecli/farmssh.go:348-358)."
    fix: "In D5 (decision-record.md:105-106), replace the blanket `port-forwarding` on each farm-user peer key with `permitlisten=\"localhost:<port>\"`, naming a loopback port that the D1 record fixes per peer, and grant no forwarding to a peer key whose sender does not use `gate.farm.transport: ssh`; state that the peer's sender forwards that port and the server for that peer dials it, so no two senders share a port. State in D5 that the peer setup script alone owns the farm user's sshd settings and that the sender's farm setup script no longer writes any sshd setting or `authorized_keys` step (line 109). Rewrite D1's Bound (line 48) and D5's Bound (lines 128-129) to say what a revoked or approved peer can still do with its key: open a session that runs only its forced command, or a remote forward on its own pinned loopback port and no other, until the peer setup script drops the key; cite sshd(8)'s `permitlisten` entry beside the existing AUTHORIZED_KEYS FILE FORMAT citation."
  - id: F2
    carries: F2
    origin: lens:interactions
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:70
    summary: "D3's carry-over of a `gate.farm.ssh` farm has no mechanism and no end state on the server: D3 makes that machine 'the first entry of the hub's peers' and lets it take runs once D1's approvals hold, but D1's live-link check and `gate.farm.peers` key on machine names while `gate.farm.ssh` holds only an SSH destination and the farm-machine record holds no machine name (internal/gatecli/farmmachine.go; support-log.md:88), so no sender can find the D1 entry or its per-peer key. On Septim, a new-build server that takes a release restarts with `-swapped` and dials every pairing stored under `<install>/pairings/` with no policy check (internal/farmserve/serve.go:331-360, internal/farmserve/pairings.go); those pairings carry no peer and no origin, and the record says neither what the server does with them nor with a missing policy file, which F2's fix asked for."
    fix: "In D3 (decision-record.md:70-71), state how the sender resolves `gate.farm.ssh` to a D1 record entry: either the D1 entry whose offer's SSH destination equals `gate.farm.ssh`, with a refusal naming `gate.farm.peers` as the way forward when none or several match, or drop the 'counts as the first entry' clause and have the operator or hub orch, from the prime worktree, name the machine in `gate.farm.peers`; update the D1, D3, D4 acceptance criterion (line 252) to match. In D4 or D6 (lines 91-93, 140), state that a farm-user server of the new build serves no pairing whose peer the policy file does not approve for the pairing's origin, that a pairing stored by an earlier build, with no peer or origin, is dropped at start with a log line naming the peer setup script and the two approvals as the way forward, and that a missing or unreadable policy file approves no peer."
  - id: F3
    origin: lens:existing-paths
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:110
    summary: "D5's forced command `lym farm entry <peer>` replaces the client's command on every farm-user login, but the sender's existing SSH sessions to the farm user each run a command of their own: the `gate.farm.transport: ssh` forward session runs `echo lymfarm-forward-ready; exec cat` and the listener waits for `ForwardReadyLine` before it holds the forward (internal/gatecli/farmssh.go:358, internal/farmlisten/forward.go), the start sends `bash` with `renderFarmStartProgram` on stdin (internal/gatecli/farmssh.go:310-338), and the package probe runs `probeFarmPackages` as a bash program (internal/gatecli/farmmachine.go:272-296). Under the forced command none of them runs, so every sender without inbound connections loses its forward and gives it up, and D5 says neither what `lym farm entry` reads nor how it tells these sessions apart."
    fix: "In D5 (decision-record.md:105 and 110-111), state the session kinds `lym farm entry <peer>` serves and how it tells them apart from `SSH_ORIGINAL_COMMAND`: a forward session, for which it prints the listener's ready line and holds while stdin stays open; a start, for which it reads the hub's pairing on stdin and starts or reaches that peer's server; and a package query, for which it prints the missing packages of a list the sender names; and that it refuses any other command with a way forward. State that the sender's start, forward and package-probe paths in `internal/gatecli` send those command words in place of a bash program, and add to the D5 acceptance criterion that a tier1 farmkit run through the farm-user entry under the SSH transport takes and finishes a run. Unverified: no sshd fixture exists in internal/testkit/farmkit, so that criterion drives `lym farm entry` with `SSH_ORIGINAL_COMMAND` set, not a real sshd."
  - id: F4
    origin: lens:bound-breaker
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:145
    summary: "D6 claims that in own-user mode 'no root step runs' and that a run sees 'its own tree, toolchain and stores', but it places only the RAM root: the server keeps pairings, per-peer directories, stores and releases under its install directory and runners take toolchains from its toolchain parent, which today are the root-made `/var/lib/lymfarm` (`lymdirs.FarmInstallDir`) and `/var/lib/lymfarm-toolchains` (`lymdirs.FarmToolchainParent`), created by the farm setup script's step 4 and defaulted in internal/farmserve/serve.go:175 and internal/farmserve/launch.go:92. The operator cannot create either without root, a place under the home is hidden by D6's own home mask, and a subordinate id cannot read the operator's 0700 directories. D8's status record (line 185) likewise has no named directory: in farm-user mode the only directory a setup step makes outside the install dir and RAM root is D4's policy directory, which the farm user may not write."
    fix: "In D6 (decision-record.md:140-145), name through `lymdirs` the own-user server's install directory and toolchain parent, at paths the operator's user can create with no root step, outside every runner mask, and readable by the subordinate ids where a runner must read them (for example inside the server's `/srv` tmpfs, or a directory the server mounts in its own mount namespace), and state which of them survive a server restart. In D8 (decision-record.md:184-185), name through `lymdirs` the status record's directory for each mode, its owner and mode, and the step that makes it: for farm-user mode a directory the peer setup script makes, writable by the farm user and readable by the operator, beside D4's policy directory in D5's list of what the script makes (line 107)."
  - id: F5
    origin: lens:walkthrough
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:169
    summary: "D7 says `lym peer keep-off <row>` records 'the language rows whose gates never run on this machine', but only this machine's own placement reads it: nothing in D4 or D5 has the server refuse or report no slot for a peer's lease of a kept-off row, so with OSL46 keeping Go off, Neve's Go hub that lists OSL46 still sends its Go runs there whenever `auto` or `farm-first` picks OSL46. The decision misses the case its Rationale names (Go is slow on OSL46), and the board entry's 'A machine can keep every gate off itself' fails for `keep-off all`."
    fix: "In D7 (decision-record.md:169-175), state that a server refuses a lease, and reports no slot to the peer's listener, for a hub whose language row the serving machine keeps off, read from the language the listener's Provision already names, so a peer's placement treats the machine as unable to take that hub's runs; add a row to the D7 acceptance criterion (line 258) that a kept-off row on the server keeps a peer's run of that row off it. If the record means keep-off to bind only this machine's own hubs, rewrite line 169 to say so and name D4's per-peer hub list as the way to keep a peer's hubs off."
  - id: F6
    carries: F11
    origin: lens:interactions
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:171
    summary: "D7's kept-off run waits for a free slot on a connected listed peer and fails only when no listed peer is connected or expected, but a peer can stay connected and never take a lease: after `lym peer serve off` (D4, line 89), which stops new leases without saying the server disconnects or reports no slot, and after a revoke on the serving side alone (D1, line 33), where the peer's server stays dialled in and refuses each lease at the policy reread. In both cases a kept-off run, and a `farm` run, waits with no end and no way forward."
    fix: "In D4 (decision-record.md:88-89), state that a server with serving off, or whose policy no longer approves a peer, reports no slot for that peer in the queue its listener mirrors, or closes that peer's connection. In D7 (decision-record.md:171-172), state that a connected peer reporting no slot counts as unable to take the run, so a kept-off run fails with its way forward when no other listed peer can take it."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
    answer: D6 now names the RAM root at lymdirs.FarmRAMRootDir inside a tmpfs over /srv in the server's own namespace; the install directory and toolchain parent it still lacks are raised as new F4.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: open
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: "Settled by the added entry \"OSL46's user-namespace settings stay unchecked; the start probe decides\"."
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
---

### [BLOCKING] A forced command does not confine a farm-user login with forwarding

**Location:** `_lym/discussion/decision-record.md:105`
**Issue:** sshd(8) on OpenSSH 10.2p1, under `command=`, says the option "applies to shell, command or subsystem execution" and that "the client may specify TCP and/or X11 forwarding unless they are explicitly prohibited".
A login with `ssh -N -R` opens no session channel, so `lym farm entry <peer>` never runs, while `port-forwarding` and `AllowTcpForwarding remote` let it bind any loopback port.
A revoked peer keeps that until the peer setup script reruns, and any peer can squat another sender's forward port.
farmwire's challenge-response proof (`internal/farmwire/proof.go`) keeps the token from leaking to a squatter, so the harm is a denial of service and a false Bound, not code theft.
The sender's setup script rewrites the sshd drop-in whole, so the `AllowTcpForwarding remote` bound cannot rest on an sshd setting while two scripts write it.
Lenses: bound-breaker F-BB1, walkthrough W1, interactions F-I3, existing-paths 4.

### [BLOCKING] The `gate.farm.ssh` carry-over has no peer lookup, and stored pairings have no fate

**Location:** `_lym/discussion/decision-record.md:70`
**Issue:** D3 has the machine `gate.farm.ssh` reaches count as the hub's first peer, but D1 keys peers by machine name and nothing maps an SSH destination to one.
On Septim, today's stored pairings carry no peer or origin, and a `-swapped` restart dials them all with no policy check.
The record does not say whether they are dropped or refused, nor what a missing policy file approves.
The sender-side check keeps code off Septim meanwhile, so no data leaves, but the acceptance row "then on that farm" has no mechanism.
Lenses: interactions F-I1, walkthrough W4, existing-paths 5, bound-breaker item 10.

### [BLOCKING] The forced command replaces the sender's start, forward and package-probe commands

**Location:** `_lym/discussion/decision-record.md:110`
**Issue:** Every SSH session the sender opens to the farm user today runs its own command.
The forward session's ready line is what the listener waits for, so under `gate.farm.transport: ssh` the forward never holds once the forced command replaces it, and OSL46-to-Septim breaks.
The start program and the package probe meet the same replacement.
D5 does not say how `lym farm entry` serves those sessions.
Lenses: existing-paths 1 to 3, walkthrough W2.

### [BLOCKING] Own-user mode names no install directory, toolchain parent or status record directory

**Location:** `_lym/discussion/decision-record.md:145`
**Issue:** D6 relocates only the RAM root.
The install directory and toolchain parent stay the root-made `/var/lib` paths, so "no root step runs" is false, and the home mask and subordinate ids rule out the home.
D8's status record has no directory a farm-user server may write and the operator may read.
Lenses: bound-breaker F-BB2, existing-paths 6, walkthrough W3 and W8, interactions F-I4.

### [BLOCKING] Keep-off does not keep a peer's runs of the row off the machine

**Location:** `_lym/discussion/decision-record.md:169`
**Issue:** Only the sending machine's placement reads keep-off, so a server that keeps Go off still takes a peer's Go runs.
OSL46, the machine the decision exists for, is the case it misses.
Lens: walkthrough W5.

### [MEDIUM] A connected peer that refuses every lease holds a kept-off run forever

**Location:** `_lym/discussion/decision-record.md:171`
**Issue:** With serving off or a one-sided revoke, the peer stays connected, so D7's "fails only when no listed peer is connected or expected" never fires.
Lens: interactions F-I2.

## Rejected

- existing-paths 7 and walkthrough W7, that `FirstDialGrace` and `RedialGrace` are listener-wide while D7 applies them per peer: while any listed peer is connected the run waits anyway, so the listener-wide reading gives the outcome D7 states; the remaining case of a connected peer that never leases is F6.
- walkthrough W6 and the existing-paths note on the start probes, that swap, interop and Windows-drive probes refuse an operator's daily machine in own-user mode: D6 keeps those probes by name, and each refuses safely, naming its way forward. The cost is that such a machine serves no peer until its operator changes the setting, the gap the added entry 'OSL46 user-namespace check is an accepted gap' already accepts for OSL46. The probes also hold D6's Bound against drvfs drives, whose files show the operator's uid with world bits.
- walkthrough W7's note that line 170 ends with a comma before "Such a run": a NIT, below this incremental round's bar for a new finding.

Focus entries, each driven:
farm-user peer identity is F1 and F3;
the carry-over is F2, with both-sides approval held by D1 and D3;
own-user confinement holds for `/srv` (masked by the server's tmpfs), `/mnt/c` (refused by the drive probe) and world-readable files under `/data` (stated in D6's Bound), and lacks the directories in F4;
the relay checks, token mode, revoke site and tent and sshd refusals of D5 held;
the grant verbs without a tent are bounded by D1's stated strand-name refusal, shell guard and admitted gap;
D7 waits and fails as the focus asks, except F5 and F6.
