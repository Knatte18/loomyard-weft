---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:111
    summary: "D6 farm-user mode shares one farm user among all peers, whose login is `restrict,port-forwarding` with no forced command (internal/gatecli/farmssh.go:298), so every approved peer runs any command as that user: it reads or rewrites other peers' hubs' code and results under /srv/lf, can register a pairing under another peer's name since a pairing names no machine or origin (internal/farmwire/pairing.go), and a revoked peer keeps all of this, not only the start script D1's Bound names."
    fix: "In D6 (and D1's Bound at line 46, D3's Bound at line 74, D4's Bound at line 88), decide how a farm-user server ties a login and a lease to one peer that the shared user cannot forge, and what bounds one peer from another's stores: either a forced command per peer key in the farm user's authorized_keys that starts only the server with that peer's identity, or one farm user per peer. State the chosen bound and what a revoked peer can still do until the setup script reruns. If the shared, unrestricted login stays, narrow D3's and D4's Bound claims to say a machine that any approved peer shares a farm user with can read the hub's code."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:67
    summary: "D3's carry-over lets Septim run a hub's code with neither machine's D1 record naming the other, against the Goal (line 6), D1's live-link rule (line 31) and the declared PATTERN-gate-farm text; nothing ends it (revoke finds no record entry, serve off and the hub list do not reach it, it runs at the whole slot count, and Septim has no policy directory until its setup script reruns), and D1's sender rule would in fact keep the run off Septim, so the D1/D3/D4 criterion asks for both outcomes."
    fix: "Rewrite D3's carry-over to state: which record entries stand in for the missing approvals on the sender and on Septim (for example, the sender's first `lym peer` verb or the server's first policy read writes an entry from the farm-machine record); that `lym peer revoke`, `lym peer serve off` and the slot cap end or bound it; what a farm-user server does when no policy file exists; and what it matches the pairing's hub short name against, since D4 names hubs by origin. Then amend the Goal's line 6 and the declared PATTERN-gate-farm text to cover the carry-over, or make the carry-over a one-time operator approval so both still hold. Update the D1/D3/D4 acceptance criterion to pin that a revoke ends a carried-over link."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:114
    summary: "D6 own-user mode runs a peer's run under the operator's uid and masks only the home directory, so every operator-owned file outside home (repositories under /srv or /data, /mnt/c on WSL) stays readable, mode 0600 included; D6's Bound that only world-readable files stay readable, as for a farm user's run, is false, and the D6 title fails."
    fix: "In D6, state how own-user mode hides operator-owned files outside the home directory: for example, a runner that maps the operator's uid to an unmapped id so owner bits no longer apply, or a mask set that covers every mount the operator can write, with the Windows-drive and interop probes kept or dropped by name. Rewrite D6's Bound (line 124) to name what stays readable under the chosen design."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:113
    summary: "D6 names no RAM root for own-user mode: today's root is the fixed /srv/lf (internal/lymdirs/dirs.go:595), which openRAMRoot creates with MkdirAll and which the operator cannot create without root, while any directory under the home is hidden by D6's own home mask and /tmp is already masked, so the claims that no root step runs and that a run sees its own tree and stores do not hold as written."
    fix: "In D6, name the own-user RAM root directory, that the operator's user can create it, and that it lies outside every runner mask (home, /tmp, /var/tmp, /dev/shm); name it through `lymdirs` per the PATTERN-lym-files constraint."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:34
    summary: "D1 has revoke remove the forced-command line on the own-user machine, but D5 (line 107) writes that line into the sender's authorized_keys; a sender's revoke of an own-user peer leaves the peer an SSH login on the sender."
    fix: "Rewrite D1 line 34 to say that `lym peer revoke` on the machine whose `approve` wrote the D5 line removes that line, and extend the D5 acceptance criterion to pin that the relay takes no session after a revoke."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:107
    summary: "D5 writes the forced-command line only for a peer whose offer says it serves in own-user mode, but D2's token (line 50) carries no serving mode, and D4 lets own-user mode start later through `serve on --own-user`, which no step carries to the senders."
    fix: "Add the serving mode to D2's token contents, and state in D4 or D5 what a later `lym peer serve on --own-user` requires of the senders (a new offer and approve on each, named as the way forward of the relay's refusal), or require the mode to be set before `offer` runs."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:97
    summary: "D5's relay refuses a hub that the sender's record does not approve for it, but the record's per-hub list holds what this machine accepts from the peer (D1 line 29, D4 line 78), the serving direction; the relay also hands out the hub's pairing token without checking `gate.farm.enabled`, against D3's switch."
    fix: "Rewrite D5 line 97 so the relay refuses a hub whose `gate.farm.enabled` is off, a hub whose `gate.farm.peers` does not name the peer, and a peer the sender's record does not approve, and drop the per-hub record check."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:95
    summary: "D5 holds one outbound session per sender, but the forced command reads one hub per session, so a sender with two hubs that name the runner gets only one listener relayed."
    fix: "State in D5 that the runner holds one session per sender hub that names it, and how it learns those hubs, or that one relay session serves every such hub of the sender."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:93
    summary: "In farm-user mode no step puts a newly approved sender's per-peer key into the farm user's authorized_keys: today only the root setup script writes it, rendered on the sender from its farm-machine record's single Key (internal/gatecli/farmmachine.go), so D1's approvals alone never make the link live."
    fix: "In D1 or D5, name which machine writes the setup script that authorizes each approved sender's per-peer key for the farm user, which keys it carries, and that the operator reruns it on the serving machine after an approve; name that rerun in `approve`'s output as the way forward."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:38
    summary: "The only bound on who runs `lym peer approve`, `serve on --own-user` and `keep-off` is the tent refusal, but on a machine where tenting is n/a (OSL46, per the tenting-na-without-landlock record) or off every agent session is untented, so an agent can approve a peer and write the operator's authorized_keys; D2's claim that the orch never approves rests on nothing there."
    fix: "In D1, add a bound that holds without a tent: for example, the verbs that grant (approve, serve on, keep-off) refuse a process inside a lym agent session, recognised by its strand identity, or the shell-guard table denies them to agents; state which, and what the orch can still run."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:133
    summary: "D7 fails a kept-off row's run that no peer can take, while placement weighs connected peers alone: right after a listener starts no peer is connected yet (FirstDialGrace in internal/farmlisten/doc.go), and with D4's default cap of 1 a full peer is the common case, so the record leaves open whether such a run waits or fails."
    fix: "State in D7 that a kept-off run waits for a slot on a connected listed peer and for a listed peer within the listener's first-dial and redial grace, and fails only when no listed peer is connected or expected, naming the way forward."
  - id: F12
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:106
    summary: "D5's Bound asserts that `restrict` plus the forced command grants no shell, pty or forward, and that the command reads the hub from the client's command, without the pin: sshd(8)'s AUTHORIZED_KEYS FILE FORMAT documents both, `restrict` turning off port, agent and X11 forwarding, pty allocation and ~/.ssh/rc, and `command=` running in place of the client's command, which it receives in SSH_ORIGINAL_COMMAND."
    fix: "In D5's Bound, cite sshd(8), section AUTHORIZED_KEYS FILE FORMAT, for `restrict` and `command=`, and state that `lym peer link` reads the hub from SSH_ORIGINAL_COMMAND; add to the D5 acceptance criterion that the test's session asks for a pty or a forward and is refused, or state that the citation alone holds it."
  - id: F13
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:96
    summary: "`lym peer link` is a new verb that hands the hub's pairing, its farm token included, to whatever is on its stdio, and D5 bounds it only as an SSH forced command; nothing says what it does when a local process or a tented session runs it, so it can hand a tent a lym credential, against PATTERN-tent-exits."
    fix: "In D5, state that `lym peer link` refuses inside a tent and refuses unless sshd started it (for example, unless SSH_ORIGINAL_COMMAND and SSH_CONNECTION are set and the authenticated key is the peer's), and name what a local caller who passes those checks could already read."
  - id: F14
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:191
    summary: "Own-user mode, and with it the operator's ruling that OSL46 can serve, rests on OSL46 allowing unprivileged user namespaces with capabilities, which the record leaves unchecked; on Ubuntu since 23.10 kernel.apparmor_restrict_unprivileged_userns can also strip them, and the writer had no way to read OSL46's settings from Neve."
    fix: "For the run's parent: have the operator run `unshare --user --map-root-user --mount sh -c 'mount -t tmpfs none /mnt'` on OSL46 and record its exit status, with the values of kernel.unprivileged_userns_clone and kernel.apparmor_restrict_unprivileged_userns, as an added decision; or accept the gap that OSL46 may serve no peer and keep the Open risks line."
  - id: F15
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:117
    summary: "D6's start probe refuses own-user mode naming the kernel setting, which reads as one sysctl; a sysctl read misses the AppArmor restriction, while the existing runner start probe (probeNamespaces in internal/farmserve/probe.go) tests the real namespace start."
    fix: "Rewrite D6 line 117 so the own-user start probe is the existing runner-namespace start with the home mask and RAM root mount, and its refusal names both kernel.unprivileged_userns_clone and kernel.apparmor_restrict_unprivileged_userns as the settings to check."
  - id: F16
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:84
    summary: "D4's farm-user policy file states no owner or mode; if the farm user, which every approved peer logs in as, can write it, a peer can raise its own cap or add hubs."
    fix: "State in D4 that the policy file and its directory belong to the operator's user and the farm user may only read them, and that the setup script makes the directory with that owner and mode."
  - id: F17
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:118
    summary: "D6 installs under one machine-wide lock it shares with the listener's install, which reads as an existing lock, but the listener's install holds only an in-process mutex (internal/farmlisten/release.go); and the listener's Update path still sends a farm of another build a bare binary, which an own-user server that swaps no binary must answer."
    fix: "In D6, mark the machine-wide install lock as new, named through `lymdirs`, serializing every hub's listener install and the own-user server's; and state that an own-user server refuses the listener's Update frame, with the down cause it reports."
  - id: F18
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:156
    summary: "On a farm-user machine D9's releases reach only the farm user's server, while the operator's own lym there, which writes D4's policy file and runs `lym farm watch`, never receives one, missing D9's purpose that every linked machine runs the same lym."
    fix: "State in D9 how the operator's lym on a farm-user machine gets the release, or narrow D9 to the serving process and name the operator's install as updated by hand."
  - id: F19
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:121
    summary: "D6's Rationale sentence on the entry's tent answer, and D5's Rationale clause that a stdio relay opens no port on the sender, are deliberation over rejected alternatives that support-log.md's Rejected alternatives already holds; D6's body (line 116) already carries the requirement not to use tenter."
    fix: "Delete D6's Rationale second sentence (line 121) and the clause after 'its own session carries the link' in D5's Rationale (line 104); keep D6 line 116 as it is."
---

### [BLOCKING] The shared farm user gives every approved peer every other peer's code

**Location:** `_lym/discussion/decision-record.md:111`

**Issue:** The farm user's login line is `restrict,port-forwarding <key> lymfarm` with no forced command (`internal/gatecli/farmssh.go:298`), so a peer's key runs any command as the one farm user D6 keeps.
The RAM root `/srv/lf` and its stores belong to that user.
D4's per-peer hubs and caps, D3's Bound that a machine outside the hub's peers never receives its code, and D1's revoke gap all rest on a peer identity the server has no way to tell apart, since a pairing names only the hub's short name and its token.

### [BLOCKING] D3's carry-over breaks the both-sides approval and nothing ends it

**Location:** `_lym/discussion/decision-record.md:67`

**Issue:** Under the carry-over neither record names the other, against the Goal's line 6, D1's line 31 and the declared PATTERN text "both machines approving it for the hub".
D1's sender rule would keep the run off Septim, so the D1/D3/D4 criterion asks both that a missing approval keeps the run off and that a `gate.farm.ssh` hub runs as before.
"Until the operator approves that peer anew" is the only end; revoke finds no entry, `serve off` and the hub list do not reach it, and Septim has no policy directory until its setup script reruns.
The Goal's line 7, that code goes only to a peer the operator named for the hub, does hold, since the operator set `gate.farm.ssh`.

### [BLOCKING] Own-user mode leaves operator-owned files outside home readable

**Location:** `_lym/discussion/decision-record.md:114`

**Issue:** A run under the operator's uid reads every file the operator owns that the home mask does not cover; a farm user's run never could, so D6's Bound and title do not hold.

### [MEDIUM] Own-user mode has no RAM root it can create

**Location:** `_lym/discussion/decision-record.md:113`

**Issue:** `/srv/lf` needs root to create, and a directory under home sits under D6's own mask.
The claim that an unprivileged user may mount tmpfs in a user namespace itself holds: the runner already starts in a nested user namespace and lays its tmpfs masks there (`internal/farmserve/launch_linux.go:24`).

### [MEDIUM] Revoke removes the forced-command line on the wrong machine

**Location:** `_lym/discussion/decision-record.md:34`

**Issue:** The line lives in the sender's `authorized_keys`, not on the own-user machine.

### [MEDIUM] The offer token carries no serving mode

**Location:** `_lym/discussion/decision-record.md:107`

**Issue:** D5's guard reads a field D2's token lacks, and a later `serve on --own-user` reaches no sender.

### [MEDIUM] The relay checks the wrong approval and skips the hub's switch

**Location:** `_lym/discussion/decision-record.md:97`

**Issue:** The record's per-hub list is the serving direction, and a hub whose switch is off still hands out its token.

### [MEDIUM] One relay session per sender cannot carry several hubs

**Location:** `_lym/discussion/decision-record.md:95`

**Issue:** The forced command reads one hub per session.

### [MEDIUM] No step authorizes a new peer's key for the farm user

**Location:** `_lym/discussion/decision-record.md:93`

**Issue:** The setup script carries one key per sender machine today, and the record names no step that adds each per-peer key.

### [MEDIUM] The tent refusal bounds nothing on a machine without tenting

**Location:** `_lym/discussion/decision-record.md:38`

**Issue:** On OSL46 agents run untented, so they can approve peers and write the operator's `authorized_keys`.

### [MEDIUM] Keep-off fails a run that a short wait would place

**Location:** `_lym/discussion/decision-record.md:133`

**Issue:** A listener that just started, or peers at their cap, leave no connected peer free, and D7 does not say whether the run waits.

### [MEDIUM] The forced command's restrictions are asserted, not pinned

**Location:** `_lym/discussion/decision-record.md:106`

**Issue:** The claim holds per sshd(8), but the record cites no source, so each round re-derives it.

### [MEDIUM] `lym peer link` run outside sshd has no stated bound

**Location:** `_lym/discussion/decision-record.md:96`

**Issue:** The verb hands the hub's pairing and token to its stdio; D1's tent refusal names only the operator's verbs, and D5 states nothing for a local or tented caller.

### [MEDIUM] OSL46's user-namespace settings are unchecked

**Location:** `_lym/discussion/decision-record.md:191`

**Issue:** The start probe is a real bound, since it fails closed and no run goes unmasked, but it does not settle the fact the operator's OSL46 ruling rests on.
Only someone on OSL46 can read it, so the parent settles it.

### [LOW] The start probe should be the real namespace start

**Location:** `_lym/discussion/decision-record.md:117`

**Issue:** A single sysctl read misses the AppArmor restriction.

### [LOW] The policy file's owner and mode are unstated

**Location:** `_lym/discussion/decision-record.md:84`

**Issue:** A writable file would let a peer raise its own cap.

### [LOW] The shared install lock is new, and the Update frame goes unanswered

**Location:** `_lym/discussion/decision-record.md:118`

**Issue:** The listener's install has no machine-wide lock today, and an own-user server meets the listener's Update path.

### [LOW] The operator's lym on a farm-user machine gets no release

**Location:** `_lym/discussion/decision-record.md:156`

**Issue:** D9 reaches the farm user's server alone.

### [LOW] Rationale restates rejected alternatives

**Location:** `_lym/discussion/decision-record.md:121`

**Issue:** The tenter and forwarded-port deliberation is in support-log.md already; the requirement it carries is in D6's body.

## Rejected

- existing-paths F1 (`pairedFarmDestination` refuses several farm machines): D3 already drops the one-farm rule that function enforces, and finding the functions that enforce it is plan-level call-site work.
- existing-paths F3 (the listener state record's single queue and forward): its field shape is an interface shape the writer was told not to gather; D4 and D5 already state the per-peer queue and forward the plan must hold.
- interactions F4 duplicate entries from walkthrough F4 and bound-breaker F4: merged into F6.
- existing-paths F2: merged into F2, as part of what leaves the carry-over unbounded.
- Focus, D5 link-ruling Open risk: not a defect. With OSL46 taking no inbound connection, no sender can log in to it, so the ruling cannot hold literally for OSL46 as a runner; what the operator meant is a question only the parent settles, and the Open risks line already raises it.
- Focus, Auto-mode assumptions: not a defect. Each line is a terse paraphrase tagged with its Decision, in a section the spec requires.
- Focus, D6 acceptance criterion: not a defect. It names the behavior and tier; the probe refusal can be driven through the `Probes` stand-in, and the home mask through the same nested-namespace runner start today's `internal/farmserve` namespace tests use.
- Focus, D8 history and D1 glossary wording: not a defect. D8 holds no history, and the glossary lines are the requirement D10 acts on.
- Focus, D6 tool facts: the tmpfs-in-user-namespace claim is pinned to user_namespaces(7) and held by the existing nested runner start; Landlock ABI 9 being absent on OSL46 and tenter not enforcing are pinned to the `tenting-na-without-landlock` record, whose Goal states both.
