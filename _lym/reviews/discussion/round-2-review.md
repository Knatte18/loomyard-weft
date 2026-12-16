---
verdict: BLOCKING
findings:
  - id: F19
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:103
    summary: "The module's peer-service tests need a stand-in for D3's hub facts reader, which lym's hubregistry and configengine fill in production, but the declared PATTERN-test-stand-ins text excepts only lymnet's contract-tested job stand-in"
    fix: "Choose one and make D3, its criteria and the declared text agree. (a) Widen the PATTERN-test-stand-ins bullet under `## PATTERN changes` to name lymnet's contract-tested job and hub-facts stand-ins, within the PATTERN rule-text cap. In D3, state that the hub facts reader's stand-in lives in the module's test support. Extend the D3 tier1 contract criterion so that lym's reader, built on hubregistry and configengine over a hubforge hub, and the stand-in return the same hub facts. (b) Alternatively, state in D3 that no module test fakes the hub facts reader. Move the D12 tier1 criterion's two-peer-service test into lym, where it drives the real reader, and say so in that criterion."
  - id: F20
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:197
    summary: "D8 frees a revoked peer's ports at once, but a revoked peer that holds an open connection with a remote forward and no session channel (ssh -N -R) keeps its listener, since sshd checks permitlisten only at the forward request and the forced command whose forward word rechecks the policy never runs"
    fix: "In D8, replace the clause that frees a revoked peer's ports at once. Keep every revoked port out of a new approval until no connection that authenticated with the revoked key can still hold it. The simplest such rule parks the port until the farm machine has booted since the revoke, read from /proc/sys/kernel/random/boot_id. Alternatively, have the farm user's server end the farm user's sshd connections of a revoked peer at its policy recheck, and park the port until it has. State the chosen rule as D8's bound. Extend the D8/D9 tier1 criterion: a revoked peer that holds an `ssh -N -R` connection open keeps its port out of a new approval. Unverified: that sshd keeps an already granted remote forward after the keys command stops printing the key. This rests on sshd(8)'s per-request check and was not run here."
  - id: F21
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:293
    summary: "D11 defaults the SSH port to 2222 on every farm-user machine, so on a plain Linux farm-user machine the root-written drop-in's lone Port line (sshdDropInText in internal/peerengine/setup.go) moves sshd off port 22 and cuts the operator's own SSH access"
    fix: "In D11, default the recorded SSH port to 2222 only in a WSL distribution, where the Windows port proxy carries it, and to 22 on any other machine, farm-user or not. Alternatively, keep 2222 and state in D9 that the drop-in keeps every port sshd listened on before beside the new one. Extend the D11 tier1 criterion with a non-WSL farm-user machine whose recorded port is 22, or whose drop-in keeps port 22."
  - id: F22
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:121
    summary: "D4 and D5 make one module test-support package the counterpart of internal/testkit/<kit>/, while D6 has that support start sshd, newuidmap and newgidmap and D5 has it start helper roles; D7 runs the testkit scans over lymnet/, whose os/exec ban PATTERN-test-isolation exempts only lymbin, tmuxkit and llmkit, so the record forces either a scan failure or an undeclared exemption"
    fix: "In D4's counterpart list and in D5, split the module's test support into two parts. The plain support package, holding the farmkit and releasekit parts, stays under the os/exec ban. One starter package, the counterpart of lymbin's exemption, alone starts helper roles, sshd, newuidmap and newgidmap, and no other test-support package imports it. In D6, name that starter package as the place the sshd container runs. In D7, state that the testkit scans apply this ban and exemption over lymnet/. Extend the D4/D7 tier0 criterion so that the scan fails on an os/exec import in the plain support package."
  - id: F23
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F4
    location: _lym/discussion/decision-record.md:201
    summary: "D8 keeps a revoked peer's ports parked on a machine whose root step predates the drop-in. That parking rests on revokes raising record.Setup, and on dropAppliedRevokes comparing it with the old setup-applied file. D9, at decision-record.md:230-231, stops revokes raising the revision and moves the applied revision to a new file. So a revoke there is freed at once, and entries parked before the new root step are never freed"
    fix: "In D8, state what a revoke or a narrowing approval stamps its revoked entry with once revokes no longer raise the setup revision. For example, stamp it with the revision of the root step that installs D8's drop-in. State which applied file dropAppliedRevokes in internal/peerengine/setup.go compares it with: the new revision file D9 names, or the new root step also writing the old setup-applied file. State that the root step installing the drop-in frees every entry parked before it. Keep the D8/D9 tier1 criterion's case of a revoke on a machine whose root step predates the drop-in."
  - id: F24
    severity: MEDIUM
    class: design
    origin: handler
    carries: F12
    location: _lym/discussion/decision-record.md:278
    summary: "D10 and D12 still rest on tool facts left for later. D10 says the logon task sets the port proxy with no prompt, which it calls inferred and not observed, for the live trial to check. D12's tagged-machine rule rests on a shared user and a marking field it calls assumed and observed nowhere yet. D10 also names its systemd restart policies and excluded exit statuses without a pin"
    fix: "In D12, settle the tagged-machine facts from Tailscale's documentation or source at tailscale 1.106.4: which status JSON field marks a tagged node, and which UserID tagged nodes share. Record the source and version, and name the field discovery reads to skip itself. In D10, cite systemd.service(5) for Restart=always, Restart=on-failure and RestartPreventExitStatus=, and name the setting that excludes the two exit statuses. For the promptless port proxy, either record an observed run of a Register-ScheduledTask task with an interactive principal and RunLevel Highest that runs netsh interface portproxy, giving its command and output, or keep it unobserved. In that case, state in D10 what the operator sees and does when the logon task cannot set the proxy. Unverified: whether a Windows run is at hand to the fixer."
  - id: F25
    severity: LOW
    class: design
    origin: lens:bound-breaker
    carries: F8
    location: _lym/discussion/decision-record.md:332
    summary: "D12 keeps a key whose offer a cap pushed out, since the other machine may already have approved it. Expiry deletes a marked key with no such guard, so a machine offline for 7 days after approving loses the key its approval names"
    fix: "In D12, make expiry match the cap rule: an expired offer's marked key stays, and only the 256-key bound removes it. Alternatively, keep expiry's removal and add to D12's Bound that an approval the other machine gave is given again once that machine has been offline past the 7-day expiry. Extend the D12 tier0 cap-and-expiry criterion to the chosen rule."
prior:
  - id: F1
    status: resolved
    answer: "D4 lists the four test counterparts, D7 runs the scans over lymnet/ with them, and the PATTERN-test-isolation and PATTERN-test-speed changes are declared. The os/exec gap inside the one test-support package is raised separately as F22."
  - id: F2
    status: resolved
    answer: "D11 records the SSH port, D12 has the offer name login user, tailnet address and port, and the dialling machine fills in a WSL farm's host address."
  - id: F3
    status: resolved
    answer: "D8 names the farm user as AuthorizedKeysCommandUser and states the accepted bound on what the farm user's lym can print."
  - id: F4
    status: open
    answer: "D8 states the parking rule for a machine whose root step predates the drop-in, but D9's move of the revision to a new file, which revokes no longer raise, breaks its mechanism. Carried as F23."
  - id: F5
    status: resolved
    answer: "D8 adds each peer's public key to the policy, and D9 stops the revision rising for policy changes and reruns for a changed port; the knock-on effect on parked ports is F23."
  - id: F6
    status: resolved
    answer: "D10 proxies the discovery port on the tailnet address alone, and D12 checks the source's UserID off WSL and states the WSL bound."
  - id: F7
    status: resolved
    answer: "D12 states keys, caps and expiry; D13 refuses on two offers under one name and states the code's length and derivation."
  - id: F8
    status: open
    answer: "Expiry now spares unmarked keys, but it still deletes a marked key the other machine may have approved, which D12's own cap rule guards against. Carried as F25."
  - id: F9
    status: resolved
    answer: "D11's Bound lists what a first run under a strand may record and start, and D15 starts the peer service only where lym peer start ran before."
  - id: F10
    status: resolved
    answer: "D11 records no mode on a WSL distribution without a farm user, and the Windows script's last step runs lym peer start again."
  - id: F11
    status: resolved
    answer: "Verified in code: serveHeld in internal/farmserve/serve.go returns ErrRunning for an own-user start before handOff, and cmd/lym/farmownuser.go execs the installed lym in place on farmExitRestart, so D10's restart premise holds."
  - id: F12
    status: open
    answer: "The tailscale fields, the WSL address change and the task registration are pinned, but the promptless port proxy and the tagged-machine facts are still left to later, and the systemd restart settings are unpinned. Carried as F24."
  - id: F13
    status: resolved
    answer: "The declared PATTERN-test-stand-ins text now excepts lymnet's contract-tested job stand-in, which matches D3; the hub facts reader's stand-in is raised as F19."
  - id: F14
    status: resolved
    answer: "Settled by the added entry \"Added after Discussion (arbiter, 2026-12-16): creel's machine mail stays on its Slack relay in this task (F14)\". Its Scope rewording and Open risks removal are still to be applied to the record."
  - id: F15
    status: resolved
    answer: "Settled by the added entry \"Added after Discussion (parent, 2026-12-16): F15: later root steps on a farm machine\". Its Open risks removal is still to be applied to the record."
  - id: F16
    status: resolved
    answer: "D8 now names the case that exists: a machine whose root step never ran has no policy directory."
  - id: F17
    status: resolved
    answer: "D4 requires lym's go.mod versions with a tier0 check, and D7 provisions from each module's go.sum without contradicting it."
  - id: F18
    status: resolved
    answer: "D13's Bound states what an offer with no release key meets and what prints when neither side trusts a key."
---

### [BLOCKING] The hub facts reader's stand-in is outside the declared stand-in exception

**Location:** `_lym/discussion/decision-record.md:103`

**Issue:** D3 has the peer service read hub facts through an interface that `cmd/lym` builds on `hubregistry` and `configengine`.
The D12 tier1 criterion runs two peer services that exchange offers with the hubs D3's reader returns.
Inside the module, which cannot run lym's reader, that test needs a hand-written reader.
`pattern/PATTERN-test-stand-ins.md` says such a fake simulates the module that fills the seam in production.
The declared change at `decision-record.md:540` excepts only "`lymnet`'s contract-tested job stand-in".
As written, the record asks for a stand-in the PATTERN text it declares still forbids.

### [BLOCKING] A revoked peer's open remote forward outlives the policy recheck

**Location:** `_lym/discussion/decision-record.md:197`

**Issue:** D8 frees a revoked peer's ports at once.
It relies on the keys command reading the policy at each login, and on the entry's `forward` word rechecking it each minute.
A client that requests `-N -R localhost:P:…` opens no session channel.
The forced command `lym farm entry <peer> forward` never runs, so nothing rechecks the policy.
The `forward` word holds only while a session's stdin stays open (`internal/farmserve/entry.go:30`).
sshd granted the forward when it was requested, so the listener on P lives as long as the connection does.
D8 then hands P to the next peer: that peer's forward fails, and the farm's dial to the pinned loopback port reaches the revoked machine.
Today's parking through `dropAppliedRevokes` (`internal/peerengine/setup.go:83`) is what kept P out of a new approval, and D8 removes it with no stated bound.

### [BLOCKING] The 2222 default moves a plain Linux farm machine's sshd off port 22

**Location:** `_lym/discussion/decision-record.md:293`

**Issue:** D11 records 2222 on every farm-user machine unless told otherwise.
`sshdDropInText` in `internal/peerengine/setup.go` writes a single `Port` line into the drop-in that the root step installs.
A drop-in `Port` line replaces sshd's default of 22.
On a non-WSL farm-user machine, running the printed root step therefore ends SSH on port 22 for every account, the operator's own included.
That can lock the operator out of a headless machine they reach over SSH.
Before D11, the operator gave the port explicitly through `--ssh`; the default is new in this record.

### [BLOCKING] One test-support package cannot both obey and escape the testkit os/exec ban

**Location:** `_lym/discussion/decision-record.md:121`

**Issue:** D4 names "its one test-support package" as the counterpart of `internal/testkit/<kit>/`, and lists the helper-role starter separately without placing it.
D5 moves the farmkit and releasekit support into that one package.
D6 says "the module's test support runs a real `sshd`" through `newuidmap` and `newgidmap`.
D7 runs the testkit scans over `lymnet/` "applying D4's counterparts as owners".
In `pattern/PATTERN-test-isolation.md`, those scans ban `os/exec` in every kit but `lymbin`, `tmuxkit` and `llmkit`.
They also ban importing those three, so the exemption never spreads.
The record does not say which module files take that exemption.
So the plan must either fail the scan or exempt the whole support package, and both depart from the declared PATTERN-test-isolation text.

### [MEDIUM] Parked ports on an older root step lose their mechanism under D9

**Location:** `_lym/discussion/decision-record.md:201`

**Issue:** This finding carries F4.
`Revoke` and the hub-drop branch of `Approve` raise `record.Setup` and stamp the revoked entry with it (`internal/peerengine/record.go`).
`dropAppliedRevokes` frees an entry once the old `setup-applied` file reaches that stamp.
D9 (`decision-record.md:230-231`) stops a revoke raising the revision and records the new revision under a new file name.
A revoke on a machine whose root step predates the drop-in then carries a stamp the old file already reached, so it is freed at once, against D8's "stay parked as today".
Entries parked before the new root step are compared with a file nothing writes any more, so they are never freed.
The D8/D9 criterion asserts the intended behaviour, but no Decision states the mechanism.

### [MEDIUM] Tool facts still left for later in D10 and D12

**Location:** `_lym/discussion/decision-record.md:278`

**Issue:** This finding carries F12.
D10 says that a logon task sets the port proxy with no prompt is "inferred from those pages, not observed; the live trial checks it".
D12 says that the shared user of tagged machines, and a field that marks one, are "assumed of Tailscale and observed nowhere yet".
Both are facts the design rests on, handed to a later step.
D10's `Restart=on-failure` with excluded exit statuses names no systemd setting and no source.
Bound-breaker's `pkaction` run confirmed the linger default, so that claim holds.

### [LOW] Expiry deletes a marked key the other machine may have approved

**Location:** `_lym/discussion/decision-record.md:332`

**Issue:** This finding carries F8.
D12 keeps a key whose offer a cap pushed out, "since the other machine may have approved it already".
Expiry removes a marked key whenever no other pending offer names its peer.
Suppose X approves Y's offer, Y's operator has not approved yet, and X is then offline for 7 days.
Y then deletes its key for X, and X's approval names a key Y no longer holds.
The Bound mentions that loss only for a flood.

## Rejected

- Interactions F-c (D9 compares with an applied port that no script records): valid, but MEDIUM, and this incremental round raises new findings only at BLOCKING. Plan can record the port beside the revision.
- Interactions F-e (`lym peer join` starts the peer service outside its unit): valid at MEDIUM, below the incremental round's bar. A second start fails to bind the same port rather than running twice.
- Existing-paths F-B (`lym peer offer --ssh` raises the revision through `storeSetupDestination`): D9's general rule, that the revision rises only when a root step changes, already covers this writer, and a changed port takes D9's rerun.
- Bound-breaker F-c and walkthrough W3 (today's logon steps run as root in the distribution): D10 changes those steps deliberately, and its tier0 criterion pins the new behaviour, so this is no contradiction in the record.
- Bound-breaker F-d (a same-user subnet router admits LAN devices): rests on Tailscale's source NAT applying to traffic from the subnet into the tailnet, which the lens did not observe. It is MEDIUM at most, below the incremental bar.
- Bound-breaker F-f (the farm user cannot traverse the test user's 0700 run directory in the container): a plausible harness obstacle, MEDIUM at most and below the incremental bar. Plan can place a readable copy of the test binary.
- Walkthrough W2 (`gate.farm.peers` still needs a hub config write after approval): the board entry requires a hub to name the peer before its code travels, so that write is by design and not a missed step.
