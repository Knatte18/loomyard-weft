---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:guard-reach"
    location: "_lym/plan/05-role-decides-runs.md:118"
    summary: "An own-user farm server decodes the raw peer record as its policy, so the farm half, the coverage and the block that cards 5 and 6 put into policyOf never reach its leases."
    fix: "In card 5, make the own-user server derive its policy from the record through policyOf. Create `plan:lymnet/peerengine#ReadRecordPolicy` -> `func ReadRecordPolicy(path string) (Policy, error)`, which reads the record file at path and returns policyOf of it, and `plan:lymnet/farmserve#Options.policy` -> `func (opts Options) policy() (peerengine.Policy, error)`, which calls it when `opts.OwnUser` is set and `peerengine.ReadPolicy(opts.PolicyFile)` otherwise. Add under Edit: `lymnet/farmserve#readPolicy` -> `func readPolicy(opts Options) peerengine.Policy`, `lymnet/farmserve#writtenPolicy` -> `func writtenPolicy(opts Options) (peerengine.Policy, error)`, `lymnet/farmserve#dialer.pinnedPort`, `lymnet/farmserve#dialer.serve`, `lymnet/farmserve#serveStored` and `lymnet/farmserve#pruneRevokedPeers`; `connection.admit` is listed already. Leave `Options.PolicyFile` at the record path, since `connection.reportQueue` watches that file. Add to the Farm paragraph: \"An own-user server reads its policy from the record through `policyOf`, so the farm half and the coverage hold at every lease in both modes.\" In card 5's tests, give `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads` a row with `OwnUser` set and a record whose peer the role does not cover, which is refused; in card 6 list the same test and add the row of a blocked peer. Unverified: that this tier0 test can set `Options.OwnUser` to a bare value. The target changes pass `lym loom validate-plan --overlay`."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: "lens:repo-invariants"
    location: "_lym/plan/05-role-decides-runs.md:122"
    summary: "Card 5 drops the farm's check of the hub's origin, while PATTERN-gate-farm, which the decision record keeps in force unchanged, requires both machines to approve the hub."
    fix: "Choose one. (a) Keep the origin check until D7 replaces it: in card 5 remove `lymnet/farmcore#AdmitOriginUnaccepted` from Delete, let `Admit` refuse in the order farm half, coverage, origin, row, and word the refusal as `printPinnedPort` does: the sender has not named that hub yet, and `gate.farm.peers` on the sender must list this farm. Drop the sentences that say the origin check goes and that `peerLink.stayUnderOriginAndPeerRefusals` loses its origin refusal, and rewrite the \"What it lets through\" paragraph to the hubs the sender named. From card 7 on `RecordPeerWord` writes those hubs, so the check needs no approval. In card 6 `AdmitPeerBlocked` becomes 6. In the overview, reword \"A farm takes any hub of a covered sender\". These targets pass `lym loom validate-plan --overlay`. (b) Accept the dropped check: the run's parent records a change of the entry PATTERN-gate-farm in the decision record's PATTERN changes, the overview repeats it, and card 5 edits `PATTERN.md` and the bullet \"Both machines approve the hub\" with the Rule line of `pattern/PATTERN-gate-farm.md`."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: "lens:affected-set"
    location: "_lym/plan/03-one-slot-pool.md:6"
    summary: "Card 3 removes Peer.Slots but leaves out two fixtures that set it, so the tests of internal/machinecli and internal/gatecli do not compile after the card."
    fix: "Add `internal/machinecli#serveOwnUser` (`internal/machinecli/start_test.go:869`) and `internal/gatecli#TestPeerLinkFlows` (`internal/gatecli/farmpeerlink_integration_linux_test.go:151` and `:187`) under Edit in card 3, and extend the sentence \"Every caller of a re-signed member is listed above\" with \"and every literal that sets `Peer.Slots` or `PolicyPeer.Slots`\". The targets pass `lym loom validate-plan --overlay`."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: "lens:affected-set"
    location: "_lym/plan/08-join-round-and-release-key.md:11"
    summary: "Card 8 raises PeerSetupRevision, but the test that asserts the literal revision=2 in the peer setup script is not among its targets, so its tier0 tests fail."
    fix: "Add `lymnet/peerengine_test#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` under Edit in card 8, and add to its tests that this test's literal at `lymnet/peerengine/peerengine_test.go:699` becomes the new revision and that the script carries the trusted key's text in its setup record. The target passes `lym loom validate-plan --overlay`."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: "lens:guard-reach"
    location: "_lym/plan/08-join-round-and-release-key.md:51"
    summary: "Neither Join's found machines (card 8) nor AdmitPeer (card 9) say what happens when the answered key is already held under another name, so a renamed peer gets a second entry with the same key."
    fix: "In card 8, extend the sentence \"`Join` checks each as `LearnPeer` does\" with: \"a key an entry already holds is that peer, so the flag binds to that entry, which keeps its recorded name until a link proves the new one, and no second entry is added\". In card 9, add to the `AdmitPeer` paragraph: \"A key an entry already holds is that peer: the entry takes the new name as `LearnPeer` rule 2 has it, and gains the `SSHLink`.\" In card 8, give the `TestPeerJoin` rows a found machine under a new name with a recorded key, after which the record still holds one entry with that key."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: "_lym/plan/09-join-over-ssh.md:12"
    summary: "HostKeyPath is named by the peer, but no card moves that file when LearnPeer renames an entry, so every later SSH session to a renamed machine fails its host key check."
    fix: "In card 9, add `plan:lymnet/peerengine#renamePeerKey` under Edit, and add to the Later sessions paragraph: \"A rename moves the `HostKeyPath` file with the key file, through `renamePeerKey`, so the next session finds the confirmed host key under the new name.\" Extend the rename row of `TestLearningAPeerFollowsItsProvenKey` that card 9 already changes with the assertion that the host key file lies under the new name alone. The target passes `lym loom validate-plan --overlay`."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/plan/10-wsl-status-feed.md:96"
    summary: "On an own-user WSL machine without its own tailscale, a missing feed is reported with the feed task and the Windows script as the way forward, though card 10 and D4 give that machine neither."
    fix: "In card 10, add to the `ErrStaleFeed` bullet: \"On an own-user machine, which gets no Windows script, the log and `lym peer list` name `lym peer join --ssh <destination>` or a `tailscale` of its own in place of the feed.\" The idle warning of `loop.refresh` and `runList` are both targets of the card already."
  - id: F8
    severity: MEDIUM
    class: decision
    origin: "lens:guard-reach"
    location: "_lym/plan/07-peers-learned.md:373"
    summary: "Card 7 says the ports' own admission bounds the key files a proving caller leaves past the cap, but in WSL every connection is admitted, so anyone who reaches the port can add key files without limit."
    fix: "Choose one. (a) Accept it: replace the sentence with \"A caller that completes a proof leaves one key file per name it gives, past the cap, as D4 has it. Off WSL only the operator's own untagged nodes can do so; behind the WSL port proxy any process that reaches the port can, and nothing bounds the number of files.\" (b) Bound it: keep a proved key of a caller that is neither an entry nor blocked under a cap of its own, oldest first. That changes D4's rule that only a key no connection has proved goes, and a caller that recorded a dropped key then meets a new key under a known name and needs `lym peer forget`, so the run's parent records it first."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: "_lym/plan/07-peers-learned.md:309"
    summary: "Card 7 holds several independently reviewable units: the learning and its exchange, the sender's placement by the peer's half, and the removal of offers and approvals."
    fix: "Split the Placement paragraph into a card of its own right after card 7, through `lym loom insert-card`. It creates `PeerNotFarming` and `PeerBlocksUs`, and edits `lymnet/farmcore#PeerEntry`, `#ChoosePeer`, `lymnet/farmcore/doc.go`, `lymnet/farmcore_test#TestChoosePeer`, `internal/gatecli#resolvePeer`, `#peerCause`, `internal/gatecli/doc.go`, `#TestFarmBar`, `#TestChoosePeerFarm` and `internal/peercli#noFarmCause`, with the third bullet of card 7's Tests. Card 7 keeps those targets only for the rename of `PeerNoneApproved` to `PeerNoneLinked` and of `Unapproved` to `Unlinked`. Between the two cards the farm still refuses an uncovered sender at every lease. Cards 8 to 12 move up by one, and card 9's `PeerSSHOnly` and card 12 name the new card under After. The insertion was not overlaid, since it renumbers cards."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/plan/06-leave-block-and-forget.md:83"
    summary: "On a machine that farms for all, block and forget still print the FarmForCommand list as the step that serves the machine again, and following it narrows the role from all to a list."
    fix: "In card 6, after \"in the words of `FarmForCommand` with every machine still covered\", add: \"With `FarmAll` set nothing bound to the machine drops, so the text names no `--farm-for`: after a block it names `--remove` alone, and after a forget it says that the machine is served again once it is learned.\""
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/plan/09-join-over-ssh.md:94"
    summary: "Card 9 does not say that --farm-for or --trust-orch in the same join may name the machine behind --ssh, and card 8's rule refuses any name that is neither linked nor found by the round."
    fix: "In card 9, add to step 2 of the join: \"The machine behind `--ssh` counts as found in this join, so `--farm-for` and `--trust-orch` may name it, and the flags bind to the entry `AdmitPeer` records.\" Add `--trust-orch` with the far machine's name to the first `TestPeerJoin` row of the card, which then asserts the entry's `TrustOrch`."
  - id: F12
    severity: LOW
    class: consistency
    origin: "lens:guard-reach"
    location: "_lym/plan/07-peers-learned.md:279"
    summary: "When a renamed peer dials, message 2 has already made and marked a key under the new name, and card 7 does not say that the rename replaces that file and drops its mark, so the cap can later remove a recorded peer's key."
    fix: "In card 7, after \"the key file through `renamePeerKey`\", add: \"which replaces a file `DiscoveryKey` made for the new name and drops that name's mark\"."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/plan/02-encrypted-peer-link.md:80"
    summary: "The bounds cards 2 and 8 state are narrower than what they send: message 2 also names the release key and message 4 a second public key, and in WSL a caller need not be the operator's own node."
    fix: "In card 2, replace the \"What it lets through\" paragraph with: \"What it lets through: any process whose connection the peer service admits learns this machine's name, its public keys for the name and the key it claims, and the release key it trusts, and nothing else before a proof.\" In card 8, extend line 45 and line 83 with: \"behind the WSL port proxy any process that reaches the port is told the same, as D4 accepts\"."
  - id: F14
    severity: LOW
    class: scope
    origin: "lens:repo-invariants"
    location: "_lym/plan/07-peers-learned.md:360"
    summary: "Card 7's text search leaves out internal/gateslot, whose docs still speak of peer approvals after the card, against the review criterion that no doc calls a machine approved."
    fix: "In card 7, add `gateslot` and `farmlive` to the braces of the search, and add `internal/gateslot/doc.go`, `internal/gateslot#Config` and `internal/gateslot#retiredFarmSlotsKey` under Edit. The hits are `internal/gateslot/doc.go:172`, `internal/gateslot/config.go:90` and `internal/gateslot/keynames.go:77`, plus the comment at `internal/farmlive/ownuser_integration_linux_test.go:31`. The targets pass `lym loom validate-plan --overlay`."
  - id: F15
    severity: LOW
    class: scope
    origin: "lens:repo-invariants"
    location: "_lym/plan/07-peers-learned.md:21"
    summary: "Cards 5 to 7 remove four verbs, and none adds them to the removedVerbs table, whose test refuses a source, stencil or skill that still names a removed verb."
    fix: "In card 7, add `cmd/lym#removedVerbs` under Edit, and say under Texts that the table gains `lym peer offer`, `lym peer approve`, `lym peer revoke` and `lym peer serve`, so `TestRemovedVerbs_NamedNowhere` holds that no way forward names them. The target passes `lym loom validate-plan --overlay`."
  - id: F16
    severity: LOW
    class: scope
    origin: "lens:affected-set"
    location: "_lym/plan/09-join-over-ssh.md:19"
    summary: "Cards 9 and 10 add files to the peers directory, and neither edits pattern/PATTERN-lym-files.md, which lists that directory's files one by one."
    fix: "Add `pattern/PATTERN-lym-files.md` under Edit in cards 9 and 10. Card 9 adds the link socket and the host key file of each peer to the peers directory's bullet. Card 10 adds the status feed file, and changes \"On a farm machine in WSL it also holds the Windows script\" to any WSL machine that gets the script. The targets pass `lym loom validate-plan --overlay`."
  - id: F17
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/plan/06-leave-block-and-forget.md:69"
    summary: "On a farm-user machine the farm server runs as the farm user and outside any unit of the operator's, so card 6's leave does not stop it, though D1 says a leave stops the farm server."
    fix: "In card 6, add to the leave bullet: \"On a farm-user machine the server runs as the farm user, so the leave cannot stop it: it says that the server gives no lease from now on and names the root command that ends it.\" The command matches the farm user's processes under the install directory, in the form `lymnet/peerengine/windowssetup.go:117` uses for root's: `sudo pkill -u <farm user> -f '^<install dir>/'`. Unverified: that the farm user's server shows that path at the start of its command line."
  - id: F18
    severity: NIT
    class: consistency
    origin: "lens:affected-set"
    location: "_lym/plan/07-peers-learned.md:177"
    summary: "Card 7 deletes the pending offers but not the constants pendingCap, sourceCap and pendingExpiry, which then have no reader."
    fix: "Add `lymnet/peerengine#pendingCap`, `lymnet/peerengine#sourceCap` and `lymnet/peerengine#pendingExpiry` under Delete in card 7. The targets pass `lym loom validate-plan --overlay`."
---

The plan carries every decision this part takes.
Two findings block: the role does not hold at the lease of an own-user farm, and card 5 breaks a PATTERN entry that stays in force.

`lym loom validate-plan --overlay` passed with `{}`, and passed again with all target changes of F1, F2 (a), F3, F4, F6, F14, F15, F16 and F18 laid over the plan together.

### [BLOCKING] The role never reaches the leases of an own-user farm

**Location:** `_lym/plan/05-role-decides-runs.md:118`, and `06-leave-block-and-forget.md:81-90`

**Issue:** `ownUserOptions` calls `opts.AsOwnUser(own, dirs.RecordPath())` (`lymnet/farmserve/modesownuser.go:125`), which sets `PolicyFile` to the record file.
`connection.admit` then decodes that file as a `Policy` through `peerengine.ReadPolicy`, and `policyOf` never runs.
Once card 5 removes `Record.ServingOff`, the member is absent there and reads as serving on, and `peers` lists every entry, covered or not.
`ownUserSenders` stops new logins alone, so a sender with an open connection keeps getting leases after `--farm-for` drops it, against D2's check at every lease.
Card 6 rests on the same file: `Record.Blocked` holds objects and the policy's member holds names.
Under one JSON name the decode fails and the farm serves no one after the first block; under two names `AdmitPeerBlocked` never answers.
Two lenses found this independently.

### [BLOCKING] Card 5 breaks the entry PATTERN-gate-farm

**Location:** `_lym/plan/05-role-decides-runs.md:122`

**Issue:** The entry reads "both machines approving the hub", and its background says "the server's policy at every lease".
After card 5 a farm takes any hub of a covered sender, so the farm approves no hub.
The decision record keeps the entry's text in this part and says that the lease's check of the hubs the link names comes with D7.
The plan reads that as leave to drop today's check, which leaves a constraint in force that the code breaks.
The constraint wins over that reading, and the choice between keeping the check and changing the entry belongs to the run's parent.
The lens raised only the stale background, as MEDIUM; I raise it because the entry itself is broken.

### [MEDIUM] Two fixtures that set Peer.Slots are missing from card 3

**Location:** `_lym/plan/03-one-slot-pool.md:6`

**Issue:** `serveOwnUser` in `internal/machinecli/start_test.go:869` and `TestPeerLinkFlows` in `internal/gatecli/farmpeerlink_integration_linux_test.go:151` and `:187` build a `peerengine.Peer` with `Slots: 1`.
Only cards 5 and 6 list them.

### [MEDIUM] Card 8's new setup revision fails a test it does not list

**Location:** `_lym/plan/08-join-round-and-release-key.md:11`

**Issue:** `lymnet/peerengine/peerengine_test.go:699` wants the literal `revision=2`, and `setup.go:348` writes `PeerSetupRevision`, which card 8 raises.
Cards 7 and 10 list the test for other reasons.

### [MEDIUM] A key held under another name gets a second entry

**Location:** `_lym/plan/08-join-round-and-release-key.md:51`, and `09-join-over-ssh.md:99`

**Issue:** A renamed machine answers with the same key, since its key file goes by the asker's name.
A join that names it before the next link adds a second, unproven entry with that key.
Rule 2 of `LearnPeer` then finds the new name taken and keeps the old one, so the flags stay on an entry that no link ever proves.

### [MEDIUM] A rename loses the confirmed host key

**Location:** `_lym/plan/09-join-over-ssh.md:12`

**Issue:** `HostKeyPath(peer string)` names the file by the machine.
Card 7's rename moves the flags, the key file and the key line, and card 9 lists neither `LearnPeer` nor `renamePeerKey`.
`dialSSHPeers` uses `StrictHostKeyChecking=yes` with that file as the only known-hosts file.
So the first session after a rename is refused, although D3 lets a proven rename keep the link.

### [MEDIUM] The stale-feed way forward names a script an own-user machine never gets

**Location:** `_lym/plan/10-wsl-status-feed.md:96`

**Issue:** `HiddenSource` is true for every WSL distribution without `tailscale`, own-user ones included.
Line 109 says such a machine gets no script, so it has no feed task either.
Its status is then `ErrStaleFeed` for good, and `lym peer list` tells the operator to run a task and a script that do not exist there.

### [MEDIUM] Nothing bounds the kept keys behind the WSL port proxy

**Location:** `_lym/plan/07-peers-learned.md:373`

**Issue:** `loop.admits` returns true for every connection in WSL, and card 10 keeps that for `HiddenSource`.
`maxExchanges` limits the exchanges at one time, not their number.
D4 says that only a key no connection has proved goes past the cap, so the growth follows the decision, but the bound the card states does not exist there.

### [MEDIUM] Card 7 is more than one reviewable unit

**Location:** `_lym/plan/07-peers-learned.md:309`

**Issue:** The card has about 250 targets.
The learning, the exchange and the removal of approvals hang together, since every fixture moves from one to the other.
The sender's placement by the peer's half does not: it reads two members that the learning writes, and the farm's own check holds without it.

### [LOW] Block and forget can talk the operator out of farming for all

**Location:** `_lym/plan/06-leave-block-and-forget.md:83`

**Issue:** `FarmForCommand(covered []string, machine string)` always prints a list, and `--farm-for` replaces the role's whole list.

### [LOW] The machine behind --ssh is not said to count as found

**Location:** `_lym/plan/09-join-over-ssh.md:94`

**Issue:** D1 lets the flags name a machine "found and shown in that same join".
A machine with no shared tailnet is never found by card 8's round, so read literally the operator needs a second join to trust its orch.

### [LOW] A rename leaves the peer's key marked for removal

**Location:** `_lym/plan/07-peers-learned.md:279`

**Issue:** `DiscoveryKey` makes and marks a key under the new name for message 2, before the claimed key is known.
`renamePeerKey` then has to overwrite that file, and the mark stays until the next proof.
D4 says that the key of a recorded peer never goes by the cap.

### [LOW] Two stated bounds are narrower than the wire

**Location:** `_lym/plan/02-encrypted-peer-link.md:80`, and `08-join-round-and-release-key.md:45`

**Issue:** Card 2 says a caller learns "this machine's name, one public key and nothing else", while its message 2 carries `ReleaseKey` and its message 4 the key toward the claimed key.
Card 8 says that only the operator's own untagged nodes are told, which does not hold behind the WSL port proxy.

### [LOW] The text search misses internal/gateslot

**Location:** `_lym/plan/07-peers-learned.md:360`

**Issue:** `internal/gateslot/doc.go:172`, `config.go:90` and `keynames.go:77` speak of peer approvals.
Card 3 rewords the pool there while approvals still exist, and no later card returns to them.

### [LOW] The removed verbs are not added to their guard's table

**Location:** `_lym/plan/07-peers-learned.md:21`

**Issue:** `cmd/lym/removedverbs_test.go` holds that no source names a verb lym no longer has.
Without the four verbs in its table, a way forward left behind passes every gate.

### [LOW] The file inventory lacks the new files

**Location:** `_lym/plan/09-join-over-ssh.md:19`, and `10-wsl-status-feed.md:15`

**Issue:** `pattern/PATTERN-lym-files.md` lists what the peers directory holds.
Card 9 adds a socket and a host key file per peer, and card 10 the feed file.

### [LOW] A leave does not stop a farm user's server

**Location:** `_lym/plan/06-leave-block-and-forget.md:69`

**Issue:** The operator's unit exists for the own-user server alone.
A farm user's server runs under another user, which `systemctl --user` of the operator does not reach, and the card names a command only for "a process outside its unit".

### [NIT] Three constants lose their readers

**Location:** `_lym/plan/07-peers-learned.md:177`

**Issue:** `RecordPending` and `unexpiredOffers` are the only readers of `pendingCap`, `sourceCap` and `pendingExpiry` in `lymnet/peerengine/pending.go`.

## Rejected

- `lens:affected-set` 3, that card 5 breaks `TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`: `pending_test.go:161` is the subtest name `TheKeyOfAPeerApprovedFromItsPendingOfferStays`, and the test calls no member card 5 deletes.
- `lens:affected-set` 5, that card 11 breaks `TestCreelCLI`: both deliveries come from `NewProgramClient(location, "SLACK")`, whose stamp card 11 keeps.
- `lens:repo-invariants` 2, that cards 2, 3 and 5 leave lines of `pattern/PATTERN-peer-join.md` stale: card 7 replaces both sections that hold those lines, and no gate or reader needs them right in between.
- `lens:repo-invariants` 3, that the `PATTERN.md` entry names `lym peer approve` until card 9: the declared text covers the SSH join, which exists only from card 9, so an earlier edit would be ahead of the code.
- `lens:repo-invariants`' open point on card 7's order: `serveOwnUser` calls `WriteSenderRecord` and `SetServing`, and card 5 lists it, so nothing in `internal/machinecli` calls `Approve` or `MakeOffer`.
- Focus on D15 step 3: the decision record's "Delivers" gives that step to `farm-starts-own-server`, and the overview says so.
- Focus on card 1's tier claim: `TestContract_TheRealTailscaleStatusCarriesTheFieldsDiscoveryReads` calls `tiercheck.Require(t, 3)`, so the claim is right, though no gate runs that tier.
- That a block ends a run on an own-user farm: a sender dropped from `ownUserSenders` only stops new sessions, and an open one runs on, as card 6 says.
