---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/07-farm-server-policy.md#cmd/lym#farmServeOptions
    summary: "Card 7 adds -test-policy and -test-policy-recheck to the production serve and probe modes, and states no bound for them. The sender writes the server's argv in its start program, and the farm user's key has no forced command (restrict,port-forwarding at internal/gatecli/farmssh.go:298). Any farm-user login can therefore restart the server with a policy file it wrote itself, which skips every admission rule D4 sets."
    fix: "In card 7's Intent, make cmd/lym#farmServeOptions honour -test-policy and -test-policy-recheck only when -test-root is also given, which sets StandIns, as the other test-only paths already are (cmd/lym/farm.go:315). Without -test-root, PolicyFile stays lymdirs.FarmPolicyDir/FarmPolicyFileName. State that bound in the Intent: what the flags skip, namely the operator's policy file, and what bounds it, namely the test mode alone. farmkit.ConnectFarm already passes -test-root (internal/testkit/farmkit/farmkit.go:296), so ProbeFlags' appended -test-policy still takes effect there. Unverified: that every other ProbeFlags caller also passes -test-root. The fixer checks each call site card 7 names."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/07-farm-server-policy.md#internal/testkit/farmkit#ProbeFlags
    summary: "ProbeFlags' policy approves farmkit.Peer for farmkit.Origin. After card 9, gatecli's pairing names machinename.Name(), which has no environment override, and the hub's HubOriginURL, which for a hubforge hub is a local warp path (internal/hubforge/hub.go:145). Every gatecli tier1 farm test is then refused as AdmitPeerUnapproved, so card 9's claim that every tier1 farm test stays admitted is false. Between cards 7 and 9 it is worse: card 7's checkServable refuses gatecli's pairings, which name no peer or origin until card 9, so card 7's batch gate fails."
    fix: "Two edits. (1) Card 9: farmRig.pair and newDotnetFarmRig start the farm with a -test-policy from farmkit.PolicyFile that approves the rig's own machinename.Name() for the rig hub's fabricengine.HubOriginURL. Pass it after ProbeFlags, so the later flag wins, as card 7 states. Card 10 builds its policies from the same two values, not from farmkit.Peer and farmkit.Origin. (2) Card 7: move the checkServable refusal of an empty Peer or Origin into card 9, which first sends them. Alternatively, keep it in card 7 and state in the overview's Shared Decisions that cards 7 to 9 land in one batch. Unverified: whether farmRig exposes the hub's prime path for HubOriginURL. The fixer reads newFarmRig."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:affected-set
    location: _lym/plan/07-farm-server-policy.md#internal/farmserve#treeStoreItems
    summary: "Card 7 nests the tree and build stores as <peer>/<hub>, but the trim walks it leaves out read one hub per top-level entry. treeStoreItems (internal/farmserve/treestore.go:188) would make a whole peer directory one trim item and remove every hub store under it, including stores a granted lease relies on. buildStoreItems (internal/farmserve/buildstore.go:185) would read each <peer>/<hub> directory as one kept build."
    fix: "Add internal/farmserve#treeStoreItems and internal/farmserve#buildStoreItems to card 7's Edit list (checked with validate-plan --overlay), and say in the Intent that both walk the <peer>/<hub> level, so that each hub store and each build stays one trim item. Also say that the store-layout tests follow the nesting: internal/farmserve/buildstore_test.go near line 60, trim_test.go near line 119, treestore_integration_test.go near line 134, and the trees/*/ glob in internal/gatecli/farmrun_integration_linux_test.go near line 1083. Their enclosing test glyphs are unverified, so the fixer resolves them with lym quarry resolve before listing them."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/07-farm-server-policy.md#internal/farmserve#connection.queueReport
    summary: "Card 7's queue report replaces only Slots with the peer's cap. Holders and Queued stay the whole farm's, every peer's runs included. The sender's chooser counts both lists against Slots (internal/gateslot/chooser.go:262-278, 338-355), so a peer whose cap is free reads the farm as full when another peer holds slots. That breaks D4's rule that a peer's auto chooser weighs the slots it can get, and every peer also receives the others' worktree paths and tiers."
    fix: "In card 7's Queue report paragraph, have connection.queueReport keep only the Holders and Queued entries of this connection's peer, picked by the scheduler caller key's <peer>/ prefix. Set Slots to the smaller of the peer's cap and the farm's slots minus the slots other peers hold. The report then shows the slots this peer can take now and names no other peer's worktrees. Add an assertion for this to the TestScheduler cap row card 7 already plans: on a two-slot farm, peer A's report with peer B holding one slot shows one free slot and no holder of B."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/01-peer-record-and-policy.md#plan:internal/peerengine#Revoke
    summary: "Revoke(dirs, peer) and SetServing(dirs, on, mode) take no farm-user fact. Dirs holds only paths, and the record keeps only the own-user Mode, so Revoke cannot select its farm-user branch that keeps a revoked peer's ports. PolicyAwaitsSetup fires whenever FarmPolicyDir is missing, including on a machine that only sends runs. There the CLI would ask for a peer setup script that has nothing to serve."
    fix: "In card 1, give Revoke and SetServing the farm-user fact that Approval already carries. Their Create lines become func Revoke(dirs Dirs, peer string, farmUser bool) (Record, PolicyWrite, error) and func SetServing(dirs Dirs, on bool, mode Mode, farmUser bool) (Record, PolicyWrite, error) (checked with validate-plan --overlay). Revoke keeps ports in Revoked only when farmUser is set. Add a PolicyWrite value, PolicyNone, for a machine that is neither farm-user nor own-user: the record alone changes and no setup script is named. In card 3, the deps' farm-user fact feeds all three verbs, and only PolicyAwaitsSetup names the peer setup script."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/07-farm-server-policy.md#internal/farmserve#connection.admit
    summary: "The server admits a lease by pairing.Peer, which the sender writes itself (card 9's newFarmPairing). Nothing ties it to the SSH key that started the server, so any farm-user key can claim an approved peer's name and take that peer's hubs and cap. Card 7's Intent states no bound for this self-claimed identity."
    fix: "Add to card 7's Admission paragraph: in this part pairing.Peer is the sender's own claim, and any key the farm user's authorized_keys holds can name another approved peer. The bound is D4's: the forced command that names the peer on its login (D5), which peer-ssh-entry-link builds. Until then, the policy limits only senders that name themselves truthfully."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/07-farm-server-policy.md#internal/farmserve#scheduler.measure
    summary: "Card 7 lets grantHeads grant a request behind a head that is not admissible now. But scheduler.measure takes a pressure reading only when the head's own slots fit (internal/farmserve/scheduler.go:165). If the head is skipped and a later request is picked, grantHeads returns again=true with no reading, and grant (lines 133-145) loops on a measure that never reads."
    fix: "Add internal/farmserve#scheduler.measure to card 7's Edit list (checked with validate-plan --overlay). In the Caps paragraph, make measure and grantHeads pick the same request: the first queued request whose peer stays within its cap and whose slots fit. measure weighs the root for that request. State whether a head that does not fit the free slots still blocks later requests, as it does today, so that the cap is the only new reason to skip one."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:affected-set
    location: _lym/plan/09-sender-peer-routing.md#internal/gatecli#renderFarmStartProgram
    summary: "The overview keys server pairings by <peer>/<hub> because two peers may pair hubs of one short name. The farm-side start script and its log are still named by hub alone (internal/gatecli/farmssh.go:315 and :498). Two peers starting a hub of one short name then overwrite each other's start script, which carries that peer's pairing token, and share one log."
    fix: "Add internal/gatecli#renderFarmStartProgram to card 9's Edit list (checked with validate-plan --overlay). In the Intent, name the start script and its log on the farm by the pairing's peer and hub, as <FarmStartScriptPrefix><peer>-<hub>. startFarmOverSSH's returned log path then follows the same name."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/09-sender-peer-routing.md#internal/gatecli#runFarmStart
    summary: "Card 9 says lym gate farm start names the peer cause while the peer is barred. But a barred choice leaves Farm.SSH as it was, which is empty for a hub naming only gate.farm.peers. runFarmStart refuses first on an empty Farm.SSH (internal/gatecli/farmssh.go:595-598), naming lym gate farm pair --ssh, so the cause with the approvals and the setup script never prints there."
    fix: "In card 9's Intent, runFarmStart checks the peer choice after loading the config and before its empty-Farm.SSH check. A barred choice refuses with peerCause. The empty-SSH refusal remains only for a hub that sets neither gate.farm.ssh nor gate.farm.peers."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/05-farmwire-peer-fields.md#internal/farmwire_test#TestDecodePairing
    summary: "TestDecodePairing's FieldNames subtest pins each message's JSON names (internal/farmwire/pairing_test.go:179-229), including Pairing's and QueueReport's. Card 5 adds peer, origin and refusal to those messages, but its Intent plans only a decode row, so the subtest fails unless its rows change too."
    fix: "In card 5's test paragraph, add that TestDecodePairing's FieldNames rows gain peer,omitempty and origin,omitempty for Pairing and refusal,omitempty for QueueReport. The target already lists TestDecodePairing, so no target changes."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/07-farm-server-policy.md#internal/farmserve#dialer.serveRuns
    summary: "Card 7 caps only the queue report's Slots. The Hello still names the farm's whole pool (internal/farmserve/dial.go:195). listenerLeaser.Farm uses that figure before the first queue report arrives (internal/gatecli/farmroute.go:95), and offersSlots uses it too (internal/gatecli/farmssh.go:506). No card says how these readers treat a peer's cap."
    fix: "In card 7's Queue report paragraph, state that serveRuns sends the first queue report before any lease is answered, so a chooser never weighs the Hello's whole pool for a peer. Also state that offersSlots keeps comparing the Hello's farm-wide count, since it judges whether the farm's server must restart with more slots, not what this peer may take."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: internal/farmserve/pairings.go:1
    summary: "pairings.go's file header says the stored pairings are one file per hub. Card 7 moves them to a directory per peer, which makes the header false, and no card rewrites it."
    fix: "In card 7's Intent, say that pairings.go's file header becomes: keeps the server's stored pairings, one file per peer and hub. The target list cannot also hold the file self glyph internal/farmserve/pairings.go, since card 7 already lists members of that file and redundant-file-target refuses the pair. The fixer makes the header change under the existing member targets."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/04-peer-shell-guard.md
    summary: "Card 4 widens TestRows_PatternsDenyAndAllow, a tier0 test (internal/shellguard/rows_test.go:26 and :39 call tiergate.Require(t, 0)), and states no estimate of the seconds it adds. The overview's tier0 budget line omits card 4."
    fix: "Add a line to card 4's test paragraph saying the rows add well under a second to one tier0 run. Add card 4 to the overview's tier0 budget line, beside cards 2, 5, 6, 8 and 9. That line is part of Shared Decisions, outside the Card Index; if the gate refuses the edit there, the card's own estimate is enough."
---

### [BLOCKING] -test-policy lets any farm-user login skip the server's policy

**Location:** `_lym/plan/07-farm-server-policy.md`, `cmd/lym#farmServeOptions`

**Issue:** `cmd/lym/farm.go` parses every test flag in serve and probe mode, and only `-test-root` gates them.
The sender's start program sets the server's argv.
The farm user's `authorized_keys` line is `restrict,port-forwarding` with no `command=` (`internal/gatecli/farmssh.go:298`).
So a farm-user login can restart the server with `-test-policy` naming its own file.
Card 7 adds that flag, and the rubric's attack-surface rule asks its Intent to state what the flag skips and what bounds it.
The Intent states neither.

### [BLOCKING] The tier1 farm tests' policy does not match the pairings gatecli sends

**Location:** `_lym/plan/07-farm-server-policy.md`, `internal/testkit/farmkit#ProbeFlags`; cards 9 and 10

**Issue:** The approving policy in `ProbeFlags` names `farmkit.Peer` and `farmkit.Origin`.
gatecli's pairing after card 9 names the real machine name and a local warp origin, so the server refuses every gatecli farm test.
Card 7's `checkServable` also refuses gatecli's pairings until card 9 sends a peer and an origin, so card 7 cannot pass its own batch gate alone.

### [BLOCKING] Nesting the stores per peer breaks the trim walks

**Location:** `_lym/plan/07-farm-server-policy.md`, `internal/farmserve#treeStoreItems`, `#buildStoreItems`

**Issue:** `treeStoreItems` reads each entry under the tree store as one hub store.
Under `<peer>/<hub>`, one trim would remove a peer's every hub store, including stores a live lease uses.
`buildStoreItems` would misread each hub directory as a build.
Card 7 lists neither walk nor the tests that read the store layout.

### [MEDIUM] The queue report caps Slots but lists every peer's holders and queued runs

**Location:** `_lym/plan/07-farm-server-policy.md`, `internal/farmserve#connection.queueReport`

**Issue:** `farmHasFreeSlots` and `farmWait` in `internal/gateslot/chooser.go` subtract every holder's and queued request's slots from `Slots`.
With other peers' runs left in the lists, a peer's free cap reads as a full farm.
The report also hands every peer the others' worktree paths.

### [MEDIUM] Revoke and SetServing cannot tell a farm-user machine from a sender

**Location:** `_lym/plan/01-peer-record-and-policy.md`, `plan:internal/peerengine#Revoke`

**Issue:** No input reaches `Revoke`'s farm-user branch.
`PolicyAwaitsSetup` also fires on a machine that only sends runs, where the CLI would name a setup script that serves nothing.

### [MEDIUM] The admitted peer is the sender's own claim, with no stated bound

**Location:** `_lym/plan/07-farm-server-policy.md`, `internal/farmserve#connection.admit`

**Issue:** `pairing.Peer` comes from the sender, and in this part no forced command ties it to the login key.
Card 7 states no bound for that.

### [MEDIUM] Skipping a capped head leaves measure weighing the wrong request

**Location:** `_lym/plan/07-farm-server-policy.md`, `internal/farmserve#scheduler.measure`

**Issue:** `measure` reads pressure only for the head's slots, while card 7's `grantHeads` may pick a later request.
`grant` can then loop with no reading.

### [MEDIUM] The farm start script stays named by hub alone

**Location:** `_lym/plan/09-sender-peer-routing.md`, `internal/gatecli#renderFarmStartProgram`

**Issue:** Two peers pairing hubs of one short name overwrite each other's start script, which carries the pairing token, and share one log.
This is the collision the overview's per-peer pairing key exists to prevent.

### [MEDIUM] lym gate farm start never names the peer cause for a hub that sets only gate.farm.peers

**Location:** `_lym/plan/09-sender-peer-routing.md`, `internal/gatecli#runFarmStart`

**Issue:** The empty-`Farm.SSH` refusal at `internal/gatecli/farmssh.go:595` runs before `startFarmOverSSH`.
Card 9 says the start names the peer cause, but on this path it never does.

### [LOW] Card 5 leaves out the FieldNames rows

**Location:** `_lym/plan/05-farmwire-peer-fields.md`, `internal/farmwire_test#TestDecodePairing`

**Issue:** The subtest pins the JSON names of `Pairing` and `QueueReport`, and card 5 changes both.

### [LOW] The Hello's whole-pool slot count stays visible to the chooser

**Location:** `_lym/plan/07-farm-server-policy.md`, `internal/farmserve#dialer.serveRuns`

**Issue:** Before the first queue report, `listenerLeaser.Farm` reads the Hello's farm-wide `Slots`.

### [LOW] pairings.go's header goes stale

**Location:** `internal/farmserve/pairings.go:1`

**Issue:** The header says one file per hub, and after card 7 that is false.

### [LOW] Card 4 gives no tier0 estimate

**Location:** `_lym/plan/04-peer-shell-guard.md`

**Issue:** The card widens a tier0 test and states no seconds.
The overview's budget line leaves it out.

## Rejected

- Repo-invariants' F1 is kept as F10 but lowered from BLOCKING to LOW. The field-name check is the `FieldNames` subtest of `TestDecodePairing`, which card 5 already targets, so the gap is in the Intent's prose and no target is missing.
- Affected-set's note on `internal/hubview/gateruns.go:200` is no finding: that comment describes the listener, which still holds one farm.

## Focus coverage

Every directive was driven, and none was departed from.

- **Fidelity:** D1 to D4 were walked clause by clause, and each clause is carried.
  - D3's down causes are in card 9's `peerCause`.
  - D4's drop of earlier-build pairings, `-swapped` start included, is in card 7.
  - D1's `revoke` message on a farm-user machine is in card 3.
- **Card order:** cards 3, 7, 8 and 9 reach cards 1, 5 and 6 through After or Uses, directly or through an earlier After. The one order defect is F2's batch gate.
- **Refusals in cards 3 and 4:** each has a reaching input, and every way forward names the operator's shell.
- **Config writes:** no card writes a hub-wide or creel config.
- **Edit glyphs and re-sign arrows:** both hold.
- **One-farm rule:** the search found no site beyond card 9's.
- **PATTERN fit:** the listed entries hold, apart from the findings above.
