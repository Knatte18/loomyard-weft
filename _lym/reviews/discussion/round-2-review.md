---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:97
    origin: "lens:bound-breaker"
    summary: "D3's key proof signs only the other side's nonce, so a process on a listed node can relay the proof between two known peers and then read and forge every frame between them, which D3's Bound says it cannot."
    fix: "In D3, replace the first bullet (line 97) with this rule. Every later connection proves the recorded key. The two sides exchange fresh ephemeral X25519 shares. Each side signs, with its key for that peer and under a fixed label of this protocol, both shares, both machine names, both recorded public keys and which side dialled. Every frame after the proof is encrypted and authenticated with keys derived from that exchange, on the link and on each farm connection between the two peer services, so a process that relays the proof can neither read nor change what follows. State that the shares and signatures are the added fields D15 names, so an older build still ignores them. In the Bound (lines 116 to 119), add that such a process can relay or cut a known peer's connection, and gains nothing by relaying it. In D6's Rationale and the first Constraint, keep that today's farmwire does not encrypt, and add that a proven connection between two peer services does so itself. In the D3, D4 acceptance bullet, add to the meeting test: a relay that passes the frames of two known peers on and changes one frame after the proof has its connection ended, and a proof made for one connection is refused on another. Facts read: lymnet/farmwire/proof.go SessionKeys derives the frame keys from the token and both challenges alone, and lymnet/peerservice/exchange.go makes that token a public constant. Unverified: whether the fixer prefers TLS 1.3 with the recorded keys pinned, which gives the same properties; either choice is fine when the record states those properties."
  - id: F2
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:430
    origin: "lens:bound-breaker"
    summary: "D15 restarts today's peer service only from a deploy, a join or an admit, but a farm listener or an own-user farm server can install the new release first; today's peer service then finds the release current, never restarts, and gate runs stop for good."
    fix: "In D15, after the sentence on the first deploy, `lym peer join` and `lym peer admit` (lines 432 to 433), add the two installers it misses. A hub's farm listener and an own-user farm server also install releases, and a release so installed is current to today's peer service, which then never restarts. So the start of a farm listener, and the start of an own-user farm server, by the new build each also restart a peer service that has recorded no build, by the same rule for one outside its systemd unit. Say where a start with no terminal names its way forward: its log and `lym peer list`. Say also that the restart in the deploy follows every production deploy that installed `lym`, signed or not, since tools/deploy/main.go returns before its last step when the machine holds no release key, when the release gate fails and when HEAD moved. Extend the D15 Review bullet at line 570 with the listener's start and the own-user server's start. Constraint for the wording: the restart belongs to lym's start of the listener and not to the package lymnet/farmlisten, since that package is in the network layer and the unit code lies in lymnet/farmserve, a farm-layer package it may not import (PATTERN-network-module). Unverified: whether systemctl --user works from inside the own-user server's namespaces, so state that the server's first process does it, before it enters them."
  - id: F3
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:247
    origin: "lens:walkthrough"
    carries: F3
    summary: "The kept copy D7 now swaps back to can be one the farm user's login refuses or one that never served: a deploy whose release gate fails leaves another build's lym beside the stored manifest, and two installs in a row replace the release that served."
    fix: "In D7, change the first swap-back bullet (lines 247 to 251). A release is kept only when the installed `lym` hashes to that release's manifest and the farm user's server has reported running that release; otherwise the earlier copy stays. On the machine that signs releases, the deploy takes the copy before it installs the new `lym`, since the install comes before the release gate and the signing. Keep the sentence that a refused release is not kept. Facts read: tools/deploy/main.go runs installBinary before the release gate and returns with \"lym is installed and no release is written\" when the gate fails; lymnet/peerengine/login.go LoginScript refuses a lym that does not hash to the manifest's lym_sha256; lymnet/lymrelease/share.go Share already makes the same hash check; lymnet/lymrelease/install.go storeRelease replaces the release directory at every install, whatever the farm user's server runs."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: open
    answer: "D7 now names a kept copy, but the copy can hold a manifest beside another build's lym, or a release that never served, so the swap back can still have nothing usable to put back."
  - id: F4
    status: resolved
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
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
    answer: "Settled by two added entries: \"The tasks split from this design wait on farm-faults-are-infra-faults\" and \"The queued peer fixes keep their place until this design is approved\"."
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
  - id: F26
    status: resolved
---

# Discussion review, round 2

### [BLOCKING] A relayed key proof puts a third process inside a proven connection

**Location:** `_lym/discussion/decision-record.md:97`

**Issue:** D3 has each side sign the other's nonce, and nothing ties that signature to the connection it is sent on.
A process M on a listed node dials A as B, and dials B as A.
Both accept M's address, and a WSL distribution accepts any caller.
M passes each nonce to the other side and hands back the real signature, so both sides count the key as proved.
The frame keys come from a public constant and two challenges that M has seen, so M reads and forges what follows:
hub farm tokens (D6), hub code, verdicts, and mail that `--trust-orch` stamps as trusted.
That breaks the Bound that such a process cannot take a known peer's entry, and D10's rule on who may instruct an agent.
It is the harm round 1's F1 was about, reached through the proof that fixed it.

### [BLOCKING] Two installers of the new build leave today's peer service running

**Location:** `_lym/discussion/decision-record.md:430`

**Issue:** `lymrelease.Install` has three callers: the peer service, a hub's farm listener (`lymnet/farmlisten/release.go:251`)
and an own-user farm server (`lymnet/farmserve/ownrelease.go:96`).
When one of the last two installs the new build first, today's peer service is later offered a release the machine already holds.
`Decide` answers that it is current, so `receiveRelease` signals no install and the service keeps today's build.
The listener or server restarts as the new build, and D6 has every farm connection go through the peer services.
Gate runs then stop until someone runs `lym peer join` or restarts the service.
D15 promises that gate runs start again once the peer service on both sides runs the release, and that an upgrade cuts no tailnet farm off.

### [MEDIUM] The kept copy for a swap back can be unusable

**Location:** `_lym/discussion/decision-record.md:247`

**Issue:** This carries round 1's F3.
On the signing machine, a deploy whose release gate fails leaves release R1's manifest beside build X's `lym`.
The next deploy keeps that pair, and the farm user's login refuses it when the swap back sends it, because the hash differs.
D7 allows no other release then, so the farm stays down.
On any machine, two installs before the farm server took the first replace the copy of the release that served.

## The focus questions

- **Identity and keys:** a tailnet address establishes the node alone, and D3 says so.
  Another process on a listed node cannot take a known peer's name or bindings, but it can relay the proof (F1).
  A blocked or unproven caller is told what D4 and D8 say, and a name given in a join binds to the key shown in it.
- **Upgrade path:** the signing machine, the role read from an old record, the last forgotten peer and the SSH-only pair each reach the new build.
  A machine whose listener or own-user server installs first does not (F2).
- **Release delivery and failure:** the failed release is not taken again, since it is recorded as refused and withdrawn from the share.
  The copy to swap back to is not always usable (F3).
  The policy holds a key for every entry before and after the new build.
- **WSL and SSH setup:** the feed runs before the operator's join and after every logon, since the script starts its task.
  The far command's guard is stated, and block, forget and rename each say what happens to the key line.
- **Trust and limits:** D10 states what a machine approved over Slack loses once it links.
  The memory-controller check before the unit starts brings D13's refusal to the operator.

## Rejected

An incremental round takes a new finding only at BLOCKING.
The items marked "below the bar" describe real gaps that do not reach it, so they are listed for the writer and not as findings.

- D7 stops the farm server when `block` drops the last `--farm-for` name, which cuts a run D8 says finishes: below the bar.
- D3's rename does not say that this machine's own key for the peer moves to the new name: below the bar, since `forget` on both sides recovers it.
- `lym peer admit` writes the key line and may pin a key before the joining side's yes: below the bar, since the operator's own login runs it.
- D15's link without key proof can displace a proven link, and a WSL machine cannot form one: below the bar, since it carries releases alone.
- A machine that answers a join's round under an offline machine's name can be named in `--trust-orch`: below the bar, since the operator sees the answer first.
- The derived send half is decided at one read, which a hub that does not read can falsify: below the bar, since `lym peer join --send` restores it.
- The peer setup script can put a refused build back over a swapped-back one: below the bar, since it takes the operator's root step.
- D4 does not name the sign that a send-only WSL machine's script has run: below the bar, a detail the plan can settle from D4's stated purpose.
- The status feed can start WSL again with stale ports: below the bar, and the behavior of `wsl.exe` it rests on was not run.
- The loopback login depends on the installed `lym`'s keys mode, so a release that breaks it blocks the swap back: below the bar.
- A run can be granted between the idle check and `release-install`: below the bar.
- The machine's own policy entry adds one slot under today's build: below the bar, and it ends with the upgrade.
- An own-user unit keeps its old text until `lym peer start`: below the bar.
- A new WSL machine that joins over SSH alone runs a Windows script it does not need: below the bar.
- The Constraint on source addresses is worded wider than D7's loopback limit allows: below the bar.
- The second Open risks bullet, on `machine-start-fa-followup-a9db22`, still stands: below the bar.
  The parent's added entry orders its removal, so whoever next edits the record deletes it, with the matching open line in the support log's Question ledger.
