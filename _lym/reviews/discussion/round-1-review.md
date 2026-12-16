---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:95
    summary: D5's module tests break PATTERN-test-isolation and PATTERN-test-speed as written, since D4's counterpart list, which D7's scans apply, omits every test concern and no PATTERN change covers them
    fix: "In D4, extend the counterpart list with the test concerns D5 introduces: the module's tier check as the counterpart of `tiergate.Require`, its test main as that of `tmuxkit.Main`, its one test-support package as that of `internal/testkit/<kit>/`, and its re-executed helper role as the one starter of a farm server in place of `lymbin.StartFarm`. In D7, say that the tier lint, the tmux-isolation scan and the testkit scans run over `lymnet/` with those counterparts. Under `## PATTERN changes`, add a `changes` bullet for `PATTERN-test-isolation` and one for `PATTERN-test-speed` that name the `lymnet` counterparts, each within the PATTERN rule-text cap, or state in D4 that PATTERN-network-module's counterpart clause overrides those two entries' named owners inside `lymnet/`. Add a tier0 criterion that the scans pass on a module test package that uses the counterparts and fail on one that uses neither."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:218
    summary: neither `lym peer start` nor discovery sets the SSH destination an offer carries and the peer setup script needs, so a discovered WSL farm offers none and the one start step misses its purpose
    fix: "In D11, state where the serving machine's SSH destination comes from on the first run. For a WSL farm that is the Windows host's tailnet address and the proxied SSH port, which the distribution cannot read itself, so name how it learns them: from the operator once, from the Windows script's logon task, or from the dialling peer's view of the address it reached. In D12, state that a discovered offer carries that destination. Add it to the D10/D11 tier1 criterion: after `lym peer start` the offer names the destination and the peer setup script is written."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:155
    summary: D8 leaves `AuthorizedKeysCommandUser` unnamed while its command runs a `lym` the farm user writes, and its bound understates what a farm user that writes that binary can print
    fix: "In D8, name the farm user as `AuthorizedKeysCommandUser`, so sshd never runs the farm user's binary as root, and say so in the Constraints line on never-root. Rewrite D8's Bound to state what the farm user's `lym` can print: any key line, options included, for the farm account alone. Either accept that as the bound, since the farm user already holds its own shell and network, or have the root-owned wrapper keep only the key from each printed line and add `restrict`, the `permitlisten` ports and the forced command itself, reading the ports from the policy. Extend the D6/D8 tier1 criterion to check that a printed line without `restrict` is refused or rewritten."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:165
    summary: D8 frees a revoked peer's ports at once, but on a machine whose root step predates D8 the old root-written authorized_keys still lets the revoked key listen on those ports
    fix: "In D8, keep today's parked-port rule (`dropAppliedRevokes` and the hub-drop branch of `Approve`) until the applied setup revision is at least the one that installs D8's drop-in, and free ports at once only from then on. State that as D8's bound for an older root step. Extend the D8 tier1 criterion: on a machine whose applied revision is older, a revoke keeps its ports out of a new approval."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:160
    summary: D8 has the keys command print a line per approved peer, but the policy holds no peer key, and the record never says that policy changes stop raising the setup revision D9's rerun rule reads
    fix: "In D8, state that each policy peer gains its public key, so the policy is the one source the keys mode reads, and that this makes the policy the farm account's login allow-list, writable by the operator's user alone. In D9, state that the setup revision rises only for a change to the root steps themselves, never for an approve, revoke, keep-off, serve or destination change, and that the peer setup script no longer carries the policy or any key. Add both to the D8 tier1 criterion, which already checks that an approval rewrites no setup script."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:202
    summary: D10 proxies the discovery port on the host's addresses as today, which is 0.0.0.0 and so the LAN, and the D12 listener checks no tailnet user, so D11's and D12's reach bounds do not hold
    fix: "In D10, proxy the discovery port on the Windows host's tailnet address alone, with its firewall rule scoped to that address, while the SSH port keeps today's listen address. In D12, have the listener accept a connection only from a source address that `tailscale status --json` lists as a peer of this machine's own `UserID`, and on a WSL farm, where it cannot read the status, state the bound plainly: any tailnet member the proxy lets in. Extend the D12 tier0 bind criterion so that it also refuses an offer from an address of another user."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:242
    summary: pending offers are keyed by a self-claimed machine name with no collision rule, the cap and age have no values, a flood evicts the genuine offer, and the short pairing code has no stated length against a tailnet member grinding its key
    fix: "In D12, state the pending cap's count and expiry age as values, key pending offers by machine name and source address, have a newer offer from the same address replace the older, and cap offers per source address so that one address cannot evict another's. In D13, have `lym peer approve <machine>` refuse while two pending offers name that machine, naming `--offer` as the way forward, and state the pairing code's length and derivation with enough bits that grinding one's own key to match a given code is out of reach. Add the name-collision refusal to the D13 tier1 criterion."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:247
    summary: D12's expiry removes the key made for a pending offer, but peer keys are one file per machine name, shared with the token flow and with an approval, so expiry can delete a live key
    fix: "In D12, state that an expiring offer removes its key only when no approved peer and no token handed out by `lym peer offer` for that name uses it, and say how lym knows that, for example a mark on a key that discovery made. Extend the D12 tier0 cap-and-expiry criterion so that an expired offer leaves an approved peer's key in place."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:228
    summary: D11's bound says that under a strand it only starts what the operator's record allows, yet its first run under a strand records the mode, writes units, enables lingering and starts the peer service, and D15 starts the service with no such limit
    fix: "In D11's Bound, state what a first run under a strand may record and start: the serving mode, the units, lingering and the peer service, which grants nothing and answers tailnet members with hub origins. Alternatively, refuse a first run under a strand and name the plain terminal as the way forward. In D15, start the peer service only on a machine where `lym peer start` has run, and otherwise name `lym peer start` as the lack."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:221
    summary: on a fresh WSL farm, D11's first run records own-user mode before the Windows script creates the farm user, and no later run may change that mode
    fix: "In D11, let a later `lym peer start` move a recorded own-user mode to farm-user once the farm user exists and that mode was recorded by `lym peer start` itself, never one the operator set with `serve`. Alternatively, have the first run on a WSL distribution record no mode until the farm user exists, printing the Windows script as the missing root step. Add the case to the D10/D11 tier1 criterion."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:205
    summary: D10 makes a systemd unit the one starter of the own-user farm server but names no restart policy, while the server already exits on a drain for a server of another handshake version
    fix: "In D10, name the units' restart policy: `Restart=` for the peer service, and for the own-user farm server how a drain exit is told from a crash. State that the replacing server after a drain starts through the unit. Add a check to the D10/D11 tier1 criterion against the recorded `systemctl` boundary."
  - id: F12
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:214
    summary: D10's and D12's tool facts are stated without an observed result or a pin
    fix: "Add the evidence each fact rests on, naming the source and its version. D12: the `tailscale status --json` fields read (`Self.TailscaleIPs`, `Peer[].TailscaleIPs`, `Peer[].Online`, `Peer[].UserID`), observed on tailscale 1.106.4. D10: WSL2's NAT address changing at each start, from Microsoft's WSL networking documentation. A logon task with highest privileges running elevated with no stored password, from the `schtasks /create` documentation for `/SC ONLOGON /RL HIGHEST`. `netsh interface portproxy` needing elevation and listening on a given address. `loginctl enable-linger` on one's own user without root, from logind's polkit action `org.freedesktop.login1.set-self-linger`."
  - id: F13
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:401
    summary: the declared PATTERN-test-stand-ins text names the lymnet job stand-in as an example of an outside stand-in made only of recordings, but D3's stand-in runs a job's commands directly and stands in for lym's own `gaterun`
    fix: "Make D3 and the declared text agree. Either reword the `PATTERN-test-stand-ins` bullet so that the `lymnet` job stand-in is an allowed exception: a working stand-in for lym's job implementation below the module's job interface, held by the contract test. Or change D3 so that the stand-in answers from recordings of lym's job implementation. Keep the bullet within the PATTERN rule-text cap."
  - id: F14
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:353
    summary: the parent's decision names creel's machine mail as a consumer of the network module, while the record keeps it on its Slack relay and asks the parent whether it moves onto peer links in this task
    fix: "For the parent: decide whether creel's machine mail moves onto peer links in this task. If it moves, the record gains a decision for the mail channel. If it stays, the Open risk becomes a board note on the `peer-machines` project, and the record drops the line."
  - id: F15
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:354
    summary: the entry asks for root steps at most once per machine, while D9 needs a further root step when a hub adds an OS package after its approval
    fix: "For the parent: accept D9's bound that a package added after approval waits for the next approval and root step, or require a design in which a later package needs no root step. In that case the record must say how packages install without root."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:164
    summary: D8's refused-write case names a policy directory an older root step made root-owned, but the peer setup script has always created it operator-owned
    fix: "In D8, replace the clause with the case that exists: a machine whose root step never ran has no policy directory, and the write there names the root step."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:101
    summary: D4 says the module uses third-party modules at the versions lym's go.sum holds, while D7's rationale says the module's selected versions may differ from the root's
    fix: "Settle one of the two. Either D4 requires the module's `go.sum` to name only versions lym's `go.sum` holds, with a tier0 check, and D7's rationale drops the differing-versions clause. Or D4 drops the versions clause and D7 keeps provisioning from each module's `go.sum`."
  - id: F18
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:268
    summary: D13 does not say what an offer with no release key meets on a machine that trusts a key, nor what the operator sees when neither machine trusts one and D16 can carry no release
    fix: "In D13's Bound, state that a machine that trusts a key approves an offer with no release key. That offer's machine pins on its own yes. State that an approval where neither side trusts a key prints that releases will not travel between the two until one side holds a release key."
---

### [BLOCKING] Module tests break PATTERN-test-isolation and PATTERN-test-speed as written

**Location:** `_lym/discussion/decision-record.md:95` (D4, with D5 and D7)

**Issue:** PATTERN-test-isolation (test) requires the following, and `cmd/lym/tmuxisolation_test.go` enforces the first:
- every test package runs through `tmuxkit.Main`;
- shared test support lives under `internal/testkit/<kit>/`;
- "a test starts a farm server or its start script only through `lymbin.StartFarm`".

PATTERN-test-speed (test) requires every test to open with `tiergate.Require`.
D5 has module tests use the module's own test main and its own tier check, keep support in a module package, and start a farm server by re-executing the test binary.
D7 runs every repository-wide scan over `lymnet/` and applies only D4's counterparts, and D4's list holds no test concern.
The declared PATTERN changes leave both entries' text unchanged, so the design violates two listed constraints as written.

### [BLOCKING] No SSH destination reaches a discovered offer

**Location:** `_lym/discussion/decision-record.md:218` (D11, D12)

**Issue:** An offer's `SSH` is set only by `lym peer offer --ssh`, which stores it as `Record.SSH`: `internal/peerengine/offer.go`, `Offer.SSH`.
`writeSetupScript` writes nothing while the record names no usable port.
A WSL distribution cannot read its host's tailnet address.
D11 and D12 never set the destination, so a farm reached by discovery offers none and gets no peer setup script, and the one start step misses its purpose.

### [BLOCKING] The keys-command user is unnamed

**Location:** `_lym/discussion/decision-record.md:155` (D8)

**Issue:** D8 writes `AuthorizedKeysCommandUser` but names no value, and its command runs the farm user's `lym`, which `installServerScript` installs as the farm user into its own 0700 directory.
If the command user is root, sshd as root runs a file the farm user can write at every login.
That breaks D9's bound and PATTERN-gate-farm's never-root clause, which the Constraints line says D8 keeps.
D8's Bound also states that the farm user can admit a key to its own account alone.
That holds for the account, but it leaves out that the binary picks the line's options, `restrict` and the forced command included.
Today the root-owned `authorized_keys` fixes those options.

### [MEDIUM] Revoke on a machine with an older root step

**Location:** `_lym/discussion/decision-record.md:165` (D8)

**Issue:** `dropAppliedRevokes` keeps a revoke's ports parked until the applied revision reaches it, because the root-written `authorized_keys` still carries the revoked line.
D8 drops that hold for every machine, and a machine whose root step predates D8 still has that line, with `permitlisten` on the freed ports.

### [MEDIUM] The policy carries no keys, and the setup revision is still raised by every policy change

**Location:** `_lym/discussion/decision-record.md:160` (D8, D9)

**Issue:** `PolicyPeer` holds `Name`, `Hubs` and `Slots` only (`internal/peerengine/policy.go`).
Today every approve, revoke, keep-off, serve and destination change raises `Record.Setup`, and the setup script embeds the policy and the keys.
The record does not say that these stop.
If they go on, each approval still asks for a root step under D9's revision rule.

### [MEDIUM] The discovery port reaches the LAN and other tailnet users

**Location:** `_lym/discussion/decision-record.md:202` (D10, D11, D12)

**Issue:** Today's Windows script proxies on `listenaddress=0.0.0.0` (`internal/gatecli/farmssh.go`, step 6), and D10 points the discovery port "on the host's addresses as today".
That contradicts D11's "opens no port off the tailnet" and D12's "Only tailnet members reach the service".
D12 filters by tailnet user only when dialling, so a node shared in from another account is also answered with hub origins.

### [MEDIUM] Pending offers: name collision, unstated cap values, flood eviction and pairing-code strength

**Location:** `_lym/discussion/decision-record.md:242` (D12, D13)

**Issue:** An offer's `Machine` is self-claimed.
D12 covers only an offer under an approved name, and D13 takes "the pending offer for that machine".
The cap and age are named without values, and dropping the oldest lets a flood evict the genuine offer.
Both genuine offers are public to any tailnet member, so with a short code of unstated length an impostor can grind its own key to match.

### [MEDIUM] Expiry can remove a live per-name key

**Location:** `_lym/discussion/decision-record.md:247` (D12)

**Issue:** `ensurePeerKey` and `peerKeyFileName` keep one key per peer name, which the token flow and `Approve` reuse.
An expiry that removes "the key made for it" can delete the key an approval or a handed-out token relies on.

### [MEDIUM] D11's strand bound against its first run and D15's start

**Location:** `_lym/discussion/decision-record.md:228` (D11, D15)

**Issue:** No record exists on a first run, so "only starts what the operator's record already allows" cannot bound the first run that D15's orchs are sent to make.
D15 also starts the peer service "when it is down" with no `lym peer start` precondition, unlike `lym machine start` in D11.

### [MEDIUM] First run on a fresh WSL farm records own-user for good

**Location:** `_lym/discussion/decision-record.md:221` (D11)

**Issue:** The Windows script creates the farm user (`useradd` in `internal/gatecli/farmssh.go`, step 4).
D11 decides the mode on the first run, before that root step, and never changes a recorded mode.

### [MEDIUM] Unit restart policy against the drain

**Location:** `_lym/discussion/decision-record.md:205` (D10)

**Issue:** The farm server drains and exits for a server of another handshake version (`internal/farmserve/handoff.go`).
With the unit as the one starter, the record must say whether the unit restarts it, and who starts the replacing server.

### [MEDIUM] D10's and D12's tool facts are unpinned

**Location:** `_lym/discussion/decision-record.md:214` (D10, D12)

**Issue:** D12 rests on `tailscale status --json`'s addresses, online state and user, and D10 rests on WSL's NAT address changing at boot, a logon task with highest privileges that stores no password, the port proxy, and lingering for one's own user.
None of these states an observed result or a pin.
The fields do exist on tailscale 1.106.4 on this machine (`Self.TailscaleIPs`, `Peer[].Online`, `Peer[].UserID`), but the record does not say so.
D8's sshd facts are pinned by sshd(8), sshd_config(5) and the D6 experiment, and D9's path is pinned by Microsoft's WSL documentation.

### [MEDIUM] The declared PATTERN-test-stand-ins text against D3's stand-in

**Location:** `_lym/discussion/decision-record.md:401` (PATTERN changes, D3)

**Issue:** The changed entry reads "Outside: … only recordings, held by a contract test, as the `lymnet` job stand-in is".
D3's stand-in "runs a job's commands directly" and replaces lym's `gaterun`-based job, which is no recording.

### [MEDIUM] Parent question: creel's machine mail

**Location:** `_lym/discussion/decision-record.md:353` (Open risks)

**Issue:** The parent's decision names machine mail as a consumer of the network module.
The record defers it, and only the parent can settle whether it moves in this task.

### [MEDIUM] Parent question: a root step for a later package

**Location:** `_lym/discussion/decision-record.md:354` (Open risks, D9)

**Issue:** The entry says root steps run "at most once per machine".
D9's bound needs another root step for a package that a hub adds after approval.

### [LOW] Root-owned policy directory premise

**Location:** `_lym/discussion/decision-record.md:164` (D8)

**Issue:** `renderSetupScript` creates `/var/lib/lymfarm-policy` with `install -d -m 0755 -o <uid> -g <gid>`, and has done so since the script was introduced.
No older root step made the directory root-owned.

### [LOW] D4's versions clause against D7's rationale

**Location:** `_lym/discussion/decision-record.md:101` (D4, D7)

**Issue:** D4 pins the module to the versions lym's `go.sum` holds, while D7 justifies provisioning two `go.sum` files by versions that may differ.

### [LOW] Offers with no release key

**Location:** `_lym/discussion/decision-record.md:268` (D13, D16)

**Issue:** D13 lets an offer carry no release key.
It does not say whether a machine that trusts a key takes such an offer, or what the operator sees when neither side trusts a key and D16 then carries nothing.

## Rejected

- Walkthrough 5, that today's keeper runs as root, against D10's claim: D10 states the new design, and the D9/D10 tier0 criterion checks that the logon task runs nothing in the distribution as root, so the change is pinned.
- Existing-paths 6, that the peer setup script's refusal names the hub-side writer D9 removes: updating each message that names a moved writer is call-site enumeration, which belongs to Plan.
- Bound-breaker's D12 flood eviction and interactions' D15 start bypass: kept, merged into F7 and F9.
- Focus check, D13's pin and D16's trusted key on a machine with no pin: they agree. `lymrelease.Trusted` returns no trust with neither a pin nor an own key, D13 pins only then, and the pairing code covers both release keys, so the first offer cannot set the trust root unseen.
- Focus check, whether the farm user's `lym` keys mode exists on installed machines: D9 installs the operator's `lym` as the farm user and checks the keys mode before it writes the drop-in, so no unknown is left.
- Focus check, the module's package split: Plan-level detail that the discussion stencil tells the writer not to gather.
- Focus check, leanness: D1's and D6's experiment rationale is the evidence pin the rubric asks for. The Auto-mode assumptions are one-line pointers. No Constraint restates a Decision beyond naming how it meets its entry.
