# Card 1 — parked-ports-by-boot

**Create:**
- `plan:lymnet/netdirs#FarmSetupRecordDir` -> `const FarmSetupRecordDir = "/var/lib/lymfarm-setup"`
- `plan:lymnet/netdirs#PeerSetupRecordName` -> `const PeerSetupRecordName = "peer-setup.json"`
- `plan:lymnet/netdirs#WindowsSetupRecordName` -> `const WindowsSetupRecordName = "windows-setup.json"`
- `plan:lymnet/netdirs#BootIDFile` -> `const BootIDFile = "/proc/sys/kernel/random/boot_id"`
- `plan:lymnet/peerengine#PeerSetupRevision` -> `const PeerSetupRevision = 1`
- `plan:lymnet/peerengine#KeysDropInRevision` -> `const KeysDropInRevision = 1`
- `plan:lymnet/peerengine#SetupRecord` -> `type SetupRecord struct`
- `plan:lymnet/peerengine#SetupRecords` -> `type SetupRecords struct`
- `plan:lymnet/peerengine#ReadSetupRecords` -> `func ReadSetupRecords(dirs Dirs) (SetupRecords, error)`
- `plan:lymnet/peerengine#readBoot` -> `func readBoot(dirs Dirs) (string, bool)`
- `plan:lymnet/peerengine#parkFreed` -> `func parkFreed(entry RevokedPeer, setup SetupRecords, boot string) bool`
- `plan:lymnet/peerengine#dropFreedParks` -> `func dropFreedParks(dirs Dirs, record Record) Record`
- `plan:lymnet/peerengine#parkedWayForward` -> `func parkedWayForward(setup SetupRecords) string`

**Edit:**
- `lymnet/peerengine#Dirs`
- `lymnet/peerengine#UserDirs`
- `lymnet/peerengine#RevokedPeer`
- `lymnet/peerengine#Record`
- `lymnet/peerengine#ReadRecord`
- `lymnet/peerengine#Approve`
- `lymnet/peerengine#pinHubs` -> `func pinHubs(record Record, peer Peer, origins []string, parked string) ([]AcceptedHub, error)`
- `lymnet/peerengine#lowestFreePort` -> `func lowestFreePort(used map[int]bool, origin, parked string) (int, error)`
- `lymnet/peerengine#Revoke`
- `lymnet/peerengine#withRevokedPorts` -> `func withRevokedPorts(revoked []RevokedPeer, peer Peer, boot string) []RevokedPeer`
- `lymnet/peerengine#SetKeptOff`
- `lymnet/peerengine#SetServing`
- `lymnet/peerengine#storeSetupDestination`
- `lymnet/peerengine#renderSetupScript`
- `lymnet/peerengine_test#machineDirs`
- `lymnet/peerengine_test#TestPolicyFileFollowsEveryChange`
- `lymnet/peerengine_test#TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts`
- `lymnet/testkit/farmkit#setPeers`
- `lymnet/peerengine/doc.go`
- `pattern/PATTERN-lym-files.md`

**Delete:**
- `lymnet/peerengine#dropAppliedRevokes`
- `lymnet/peerengine#Dirs.appliedPath`
- `lymnet/netdirs#PeerSetupAppliedName`

**Intent:** D8's parked ports: a revoked or dropped port is freed by a boot, not by a setup revision.

The root steps record what they ran under a new root-owned directory, `netdirs.FarmSetupRecordDir`, never in the old `setup-applied` file, which a script of an earlier build may hold at a higher number.
`SetupRecord` is one root step's record: `revision` (int), `boot` (the boot id it ran in, string, may be empty) and `port` (the SSH port it set, string), all JSON.
`SetupRecords` holds the peer setup script's record (`Peer`, from `PeerSetupRecordName`) and the Windows script's (`Windows`, from `WindowsSetupRecordName`), each a pointer that is nil when its file is missing.
`ReadSetupRecords` reads both under `Dirs.SetupRecordDir`; a missing file is nil, an unreadable or malformed one is an error.
`Dirs` gains `SetupRecordDir` and `BootIDFile`; `UserDirs` sets them to `netdirs.FarmSetupRecordDir` and `netdirs.BootIDFile`.
On a hand-built `Dirs` an empty `SetupRecordDir` reads as no record, and an empty `BootIDFile` reads as an unknown boot, which frees no parked port.
`readBoot` returns the trimmed content of `BootIDFile`, and false when it is empty or cannot be read.

`PeerSetupRevision` is the revision the peer setup script carries, and `KeysDropInRevision` the revision at which the script first writes the keys-command drop-in; both are 1.
The revision rises only when a root step itself changes, never for an approve, revoke, keep-off or serve.
So `Record.Setup` and `RevokedPeer.Setup` are removed, and no verb raises a revision: `Approve`, `Revoke`, `SetKeptOff`, `SetServing` and `storeSetupDestination` drop their `next.Setup++`.
A record an earlier build wrote still decodes: its `setup` keys are left unread.
`renderSetupScript` writes `revision=` from `PeerSetupRevision`, and its last step writes the peer setup record in place of `setup-applied`:
`install -d -o root -g root -m 0755` of the record directory, then a root-owned 0644 JSON file holding the revision, the boot read from `/proc/sys/kernel/random/boot_id` and the port.

`RevokedPeer` gains `Boot`, the boot the revoke or narrowing approval ran in; `withRevokedPorts` stamps it from `readBoot` (empty when unknown).
`parkFreed` is D8's rule: an entry is freed only when `setup.Peer` is not nil, its revision is `KeysDropInRevision` or later, the current boot is known, and that boot differs from `setup.Peer.Boot` and from the entry's `Boot`; an entry with no `Boot` (an earlier build's) needs only the first difference.
`dropFreedParks` replaces `dropAppliedRevokes` at every call site (`ReadRecord` and each locked verb) and drops the freed entries.
`pinHubs` still keeps every parked port out of reach.

`Approve` of a token whose public key differs from the approved peer's key is a key change, which revokes the old key on a farm-user machine:
it parks every port the peer held, with the boot, and pins fresh ports for every hub the approval names, unchanged origins included, so no new port is one the old key's `ssh -N -R` connection may still hold.
A narrowing approval parks its dropped ports as today, with the boot.
Parking stays a farm-user machine's alone, as today.

`lowestFreePort`'s refusal, reached when every port from `PeerPortFirst` to `PeerPortLast` is pinned or parked, names the steps that free parked ports, which `parkedWayForward` words from the setup records:
where the drop-in's root step has not run (no peer setup record, or one below `KeysDropInRevision`), `lym peer start` and the root step it prints, then a reboot of the farm machine;
elsewhere a reboot of the farm machine, or `wsl --shutdown` on the Windows host of a WSL farm.
`Approve` hands `pinHubs` that wording; a machine with no farm user hands an empty one and the refusal names `lym peer revoke` alone, as today.

Tests, tier0 (`TestPolicyFileFollowsEveryChange`, about 0.5 s more on one tier0 run):
`machineDirs` gives each machine a temp `SetupRecordDir` and a `BootIDFile` the test writes.
The test's `approve` closure keeps one offer token per peer name, so a re-approval keeps the peer's key and a narrowing approval reaches the narrowing branch, not the key change;
the key-change row makes a second token for the peer explicitly.
The subtest that walks approve, serve and revoke is reworked to the boot rule, each row with a literal expected port:
a revoke's ports stay parked while the boot equals the revoke's; while the boot equals the peer setup record's; and, on a machine whose peer setup record is missing or below `KeysDropInRevision`, after the boot changed; they are freed once the record is at `KeysDropInRevision` and the boot differs from both.
A narrowing approval's dropped port follows the same rule.
New rows: an approval with a changed key gets fresh ports for all its hubs and parks the old ones; an entry an earlier build wrote, put in the record file as literal JSON with `"setup": 3` and no boot, is freed once the drop-in's peer setup record exists and the boot changed since it.
The test writes the peer setup record as literal JSON, the format the script writes.
`TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts` (tier1) wants `revision=1` and the record step in place of `revision=3` and `setup-applied`; its other checks stay as they are.

`farmkit`'s `setPeers` re-approves a peer the record already holds with no token, which keeps its key and its ports, and makes an offer only for a peer it adds;
otherwise every `farmkit.WritePolicy` rewrite that keeps the kit's peer would be a key change that moves its port,
which the farmserve tests rewriting one peer's policy (`connection_test.go`, `listenersocket_integration_linux_test.go`) read as stable.

`doc.go` and the lym-files background, which name `PeerSetupAppliedName` and the revision that frees ports, say the boot rule and the record directory instead.

**ImpactSummary:** Peerengine's record and its four verbs change their freeing rule and drop the revision; netdirs loses one name and gains four; no caller outside lymnet reads `Record.Setup` or `RevokedPeer.Setup`.
