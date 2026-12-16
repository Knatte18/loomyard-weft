# Card 2 — peer-setup-script

**Create:**
- `plan:internal/lymdirs#PeerSetupScriptName` -> `const PeerSetupScriptName = "peer-setup.sh"`
- `plan:internal/lymdirs#PeerSetupAppliedName` -> `const PeerSetupAppliedName = "setup-applied"`
- `plan:internal/peerengine#SSHAliveSeconds` -> `const SSHAliveSeconds = 15`
- `plan:internal/peerengine#SSHAliveCount` -> `const SSHAliveCount = 3`
- `plan:internal/peerengine#Dirs.SetupScriptPath` -> `func (d Dirs) SetupScriptPath() string`
- `plan:internal/peerengine#Record.SetupPort` -> `func (r Record) SetupPort() (string, bool)`
- `plan:internal/peerengine#writeSetupScript` -> `func writeSetupScript(dirs Dirs, record Record, farmUser bool) error`
- `plan:internal/peerengine#renderSetupScript` -> `func renderSetupScript(dirs Dirs, record Record, port string) (string, error)`
- `plan:internal/peerengine#authorizedKey` -> `func authorizedKey(publicKey string) (string, error)`
- `plan:internal/peerengine#dropAppliedRevokes` -> `func dropAppliedRevokes(dirs Dirs, record Record) Record`
- `plan:internal/peercli#setupNote` -> `func setupNote(dirs peerengine.Dirs, record peerengine.Record) string`
- `plan:internal/peercli#productionDirs` -> `func productionDirs() (peerengine.Dirs, error)`
- `internal/peerengine/setup_integration_test.go`
- `plan:internal/peerengine_test#TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts` -> `func TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts(t *testing.T)`

**Edit:**
- `internal/peerengine#Dirs`
- `internal/peerengine#Record`
- `internal/peerengine#RevokedPeer`
- `internal/peerengine#OfferRequest`
- `internal/peerengine#MakeOffer`
- `internal/peerengine#ReadRecord`
- `internal/peerengine#Approve`
- `internal/peerengine#Revoke`
- `internal/peerengine#withRevokedPorts` -> `func withRevokedPorts(revoked []RevokedPeer, peer Peer, setup int) []RevokedPeer`
- `internal/peerengine#SetServing`
- `internal/peerengine#writePolicy`
- `internal/peerengine_test#TestPolicyFileFollowsEveryChange`
- `internal/peerengine/doc.go`
- `internal/peercli#productionDeps`
- `internal/peercli#newCommand`
- `internal/peercli#setupWayForward`
- `internal/peercli#policyNote`
- `internal/peercli#runOffer`
- `internal/peercli#runApprove`
- `internal/peercli#runRevoke`
- `internal/peercli#runServe`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli/doc.go`
- `docs/gate-farm.md`

**Extends:**
- `internal/lymdirs/doc.go`
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `internal/farmcore#ParseDestination`
- `internal/peerengine#policyOf`
- `internal/shell#Posix`

**After:**
- `1-farm-entry`

**Intent:** Render the serving machine's peer setup script from the D1 record, and free a revoked peer's ports once it ran (D5, D4, D1).
The script is POSIX `sh`, run by the operator as root inside the distribution that serves, as `sudo sh <path>`.
It lies beside the record as `peers/peer-setup.sh`, mode 0600.

Record and places:

- `Record` gains `SSH`, the destination this machine's offers name, and `Setup`, a revision.
  Every locked change on a machine with the farm user raises it by one, whether or not a script could be written then.
- `RevokedPeer` gains `Setup`, the revision the revoke itself made: a script of that revision or a later one no longer holds the peer's key.
  Its comment also covers a narrowed peer: an approval that names fewer hubs makes an entry for the dropped hubs' ports,
  since the applied key line still lets that peer listen on them.
- `Dirs` gains `Lym`, the path of the operator's `lym`; empty writes no script, as in every kit and engine test that names none.
  `peercli`'s `productionDirs` fills it from `selfexec.LymBinary`; `peerengine.UserDirs` stays as it is.
- `OfferRequest` gains `FarmUser`.
  `MakeOffer` with it set and a non-empty `SSH` that differs from the record's stores the destination under the record's lock and rewrites the script.
  This lets `lym peer offer` change the sshd port a later root run sets.
  It is bounded to a numeric port from 1 to 65535: the script takes nothing else of the destination.
  It stores only a destination that logs in as `lymdirs.FarmUserName`, which `farmcore.ParseDestination` tells.
  A record of own-user mode may offer its operator's own destination, whose port is no farm sshd's, and `Record.SSH` stays as it was then.

`writeSetupScript`, in `internal/peerengine/setup.go`, runs in the locked step that writes the policy,
in `Approve`, `Revoke`, `SetServing` and `MakeOffer`.
`SetServing` is among them because the script carries the policy, and a stale one would undo a `serve off`.
It writes nothing without the farm user, without `Dirs.Lym`, or while `Record.SetupPort` finds no port.
`SetupPort` reads the port from `Record.SSH` through `farmcore.ParseDestination`; `peerengine` imports `farmcore`, which imports only the standard library.

The script, in this order, under `set -eu`:

1. Refuses when not run as root, naming `sudo sh <path>`.
   It refuses when `runuser`, which ships in util-linux, is missing.
   It refuses when the farm user is missing, naming the farm setup script `lym gate farm pair` writes on a sender.
   The script is written only where that user exists, so the input is a script copied to another distribution, or a user removed since.
2. Makes `lymdirs.FarmPolicyDir` with mode 0755, owned by the operator's numeric user and group, taken at render time.
   Writes the policy file there with mode 0644 from `policyOf(record)`, through a temporary file and a rename, owned by the operator too.
3. Installs the operator's `lym` as `lymdirs.FarmServerName` in `lymdirs.FarmInstallDir`, owned by the farm user with mode 0700.
   Root only opens the operator's `lym` and pipes it in.
   Every other step inside that directory runs as the farm user, in one `runuser -u` call with `lymdirs.FarmUserName` that reads the piped `lym` from its stdin,
   so the lock below holds from its first step to the rename.
   What the farm user plants there, a link or a pid, is so followed with the farm user's own rights alone:
   it can neither redirect a root write nor have root end another user's process.
   That call first saves the piped bytes to a temporary file beside the target, and installs unless `cmp -s` finds the installed file identical to it.
   A running server starts its runners from that path, so the script first takes `lymdirs.FarmServerLockName` with `flock -n`.
   When a server holds the lock, it sends SIGTERM to the pid in `lymdirs.FarmServerPidName` and waits up to a minute for the lock.
   A lock still held fails the script, naming that pid, or the lock file while a server in its start probes has written no pid yet.
   Its way forward is to end that server's process and run the script again.
   The lock file stays the farm user's.
   The temporary file is renamed onto the target.
   An operator's `lym` older than the farm's release heals itself: the next sender pushes its release again, whose serial is above none running.
   The opposite case is an operator's `lym` older than the farm entry: it answers every login with the unknown-mode line and exit 2.
   A sender's `entryFailure` words that as an installed `lym` older than the farm entry,
   and its way forward is a signed release of the sender's build or later, or a run of this script with the operator's `lym` of that build.
4. Writes the farm user's `authorized_keys` whole, owned by root with mode 0644 in a root-owned `.ssh` of mode 0755, so only root writes it.
   It removes the line an earlier farm setup wrote for root, `sed -i '/ lymfarm$/d' /root/.ssh/authorized_keys`, when that file exists.
5. Writes `/etc/ssh/sshd_config.d/10-lymfarm.conf` whole:
   `Port`, `PermitRootLogin no`, `GatewayPorts no`, `AllowTcpForwarding remote`, `AllowStreamLocalForwarding no`,
   `ClientAliveInterval` and `ClientAliveCountMax`.
   The last two take `SSHAliveSeconds` and `SSHAliveCount`.
   `AllowStreamLocalForwarding` is a setting apart from `AllowTcpForwarding` and defaults to `yes`.
   `permitlisten` and `AllowTcpForwarding remote` bound TCP forwards alone,
   and `handoff.sock` in the install directory takes a pairing of any peer name,
   so a peer's key must never reach a unix-socket forward past its forced command, with `port-forwarding` on its line or not.
   It checks the configuration with `sshd -t`, restarts sshd with today's socket-activation steps and checks that the port listens.
6. Writes the script's revision to `lymdirs.PeerSetupAppliedName` in the policy directory as its last step, and prints `Ready`.

Each peer of the record gets one line:
`restrict,port-forwarding,permitlisten="localhost:<port>",…,command="<install dir>/lym farm entry <peer>" <type> <key> lym-peer-<peer>`.
A peer with no accepted hub gets `restrict` and the command with no `port-forwarding`,
because `port-forwarding` with no `permitlisten` would let it listen on every port.
`authorizedKey` parses the offer's key and marshals it again, so no option, comment or second line of a peer's offer reaches a script root runs.
Every other value a script line takes is a constant, a number, a name `machineNamePattern` admits or text `shell.Posix().Quote` quotes.

`dropAppliedRevokes` drops each `Revoked` entry whose `Setup` is at or below the applied revision.
A missing or unreadable file frees nothing, whatever the entry's revision.
An entry an earlier build wrote reads as revision 0, and any script that ran since frees it, because no script of this build holds its key.
`ReadRecord` applies it, and so does every locked change before it pins a port.
`Approve` on a farm-user machine puts the ports of the hubs an approval drops into the peer's `Revoked` entry, through `withRevokedPorts`,
with the revision of that approval, so `dropAppliedRevokes` frees them by the same comparison.
`peercli`'s `runList` already lists a peer that is both approved and in `Revoked` as approved alone.
A peer approved again for a dropped hub before the script runs takes a new port, since its own `Revoked` ports stay held, and its key line follows at the next run.
A port freed too early would let the revoked key still listen on another peer's port, so the test covers both sides of that comparison.
A live session of a revoked peer may hold a port past the script's run; the token proof still keeps its listener from passing as another's.

The verbs:

- `approve` and `revoke` on a farm-user machine always end their note with the way forward: the operator runs `sudo sh <script path>` there.
- While the record names no destination, `setupNote` says so instead.
  Its way forward is `lym peer offer <machine> --ssh ssh://lymfarm@<host>:<port>` on this machine, whose result names the script.
- `offer` with `--ssh` on a farm-user machine adds the same note.
  When the port moved, it says each earlier peer needs a fresh offer.
- `serve on` and `serve off` name the script only while the policy directory is missing, as today.

`internal/peerengine/setup_integration_test.go` is tier1, since it runs `sh -n` over the rendered script.
Its one test approves a peer for two hubs and one for none, and reads the script.
It checks the whole authorized lines, the drop-in's lines, `AllowStreamLocalForwarding no` among them, the policy text and the applied revision,
and that `sh -n` accepts the script.
One offer's key carries a comment with a quote and a command; the line must hold the key's type and data alone.
`TestPolicyFileFollowsEveryChange` gains a step in its first row.
After gamma's approval it writes the revision before alpha's revoke and sees the next peer pinned past the held ports.
It then writes the record's current revision and sees a further peer take alpha's lowest port.
A further step approves a peer again for fewer hubs and sees the dropped hub's port held past a further peer until that approval's revision is written.
The row needs no `Dirs.Lym`, since the revision rises without a script.
`TestPeerVerbs` checks the script's path in the approve and revoke notes of its farm-user row.
`newHarness` sets `Dirs.Lym`, and neve first runs `offer septim --ssh`, without which its record names no destination and the note names no script.
The widened tier0 tests add under 0.1 seconds.

`docs/gate-farm.md` gains the peer setup script in its Peers section: what it writes, that a changed `lym` ends the running server's runs, and when to rerun it.

**ImpactSummary:** The peer record gains three fields an older lym ignores; every change of a farm-user machine's record now rewrites one script.
