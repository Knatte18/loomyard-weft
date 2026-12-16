# Card 12 — own-user-links

**Create:**
- `plan:internal/farmserve#Sender` -> `type Sender struct`
- `plan:internal/farmserve#errHubUnlisted` -> `var errHubUnlisted = errors.New("the sender no longer lists the hub")`
- `plan:internal/farmserve#server.followSenders` -> `func (s *server) followSenders()`
- `plan:internal/farmserve#server.askHubs` -> `func (s *server) askHubs(ctx context.Context, sender Sender) ([]string, error)`
- `plan:internal/farmserve#server.openLink` -> `func (s *server) openLink(ctx context.Context, sender Sender, hub string) (net.Conn, farmwire.Pairing, error)`
- `plan:internal/farmserve#readLinkPairing` -> `func readLinkPairing(r *bufio.Reader, peer, hub string, version int) (farmwire.Pairing, error)`
- `plan:internal/farmserve#linkFailure` -> `func linkFailure(sender Sender, machine string, err error, printed string) error`
- `plan:internal/farmserve#TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub` -> `func TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub(t *testing.T)`
- `plan:cmd/lym#farmOwnUserSenders` -> `func farmOwnUserSenders(dirs peerengine.Dirs, home string) func() ([]farmserve.Sender, error)`
- `internal/gatecli/farmlink_integration_linux_test.go`
- `plan:internal/gatecli#TestAnOwnUserRunnerTakesRunsOverThePeerLink` -> `func TestAnOwnUserRunnerTakesRunsOverThePeerLink(t *testing.T)`

**Edit:**
- `internal/farmserve#Options`
- `internal/farmserve#OwnUser`
- `internal/farmserve#dialer`
- `internal/farmserve#dialer.pass`
- `internal/farmserve#dialer.loop`
- `internal/farmserve#dialer.replaceCandidates`
- `internal/farmserve#serveStored`
- `internal/farmserve/doc.go`
- `cmd/lym#farmOwnUserOptions`
- `cmd/lym#farmServeOptions`
- `cmd/lym#unboundedWaitFiles`
- `PATTERN.md`
- `pattern/PATTERN-gate-farm.md`
- `docs/gate-farm.md`
- `docs/overview.md`

**Extends:**
- `pattern/PATTERN-daemon-wakeups.md`

**Uses:**
- `internal/farmserve#newDialer`
- `internal/farmserve#isPlainName`
- `internal/farmserve#checkServable`
- `internal/farmserve#OwnUserServeArgs`
- `internal/farmserve#requireSubordinateIDs`
- `internal/peerengine#SyncLinkLine`
- `internal/testkit/farmkit#WriteSenderRecord`
- `internal/testkit/lymbin#StartUnprivilegedFarm`
- `internal/gatecli#newFarmRig`
- `internal/gatecli#callEnv`
- `internal/gatecli#setGateKey`
- `internal/gatecli#farmRig.awaitState`
- `internal/hubregistry#Records.Record`
- `plan:internal/testkit/sshkit#ForcedCommand`

**After:**
- `4-start-word`
- `8-live-peers`
- `10-peer-link-relay`
- `11-relay-key-line`

**Intent:** Have an own-user server hold an outbound SSH session per hub of each sender it serves, and speak `farmwire` over it (D5).

`OwnUser` gains `Senders`, which lists the peers of this machine's record, read anew at each call.
A `Sender` is a peer's name, its SSH destination and a function that builds the ssh command for given words.
`farmOwnUserSenders` in `cmd/lym/farmownuser.go` builds them from `peerengine.ReadRecord`, `Dirs.KeyPath` and `peerengine.SSHCommand`, with the keepalive options.
It passes `-F` with the operator's `~/.ssh/config`, or `none` when there is no such file.
The server's user namespace shows the files of `/etc/ssh/ssh_config.d` as owned by no known user, which ssh refuses; `-F` leaves the system's config out.

`followSenders`, in `internal/farmserve/link.go`, is started by `serveStored` in own-user mode alone, beside the stored pairings.
Each sender has one loop:

- It asks `hubs` at once and then once every `Options.HubsRecheck`, where 0 means a minute and the least is a second, and starts a dial loop for each listed hub that has none.
  A failed ask waits by `Options.Backoff`, doubling to `farmwire.RedialBackoffCeiling` as the listener's SSH sessions do.
- A name that is no plain name is dropped, since it becomes a directory and part of a key.
- A sender whose offer names no destination gets no ask.
  Its cause names a fresh `lym peer offer <this machine> --ssh <destination>` there,
  and then `lym peer approve <sender> --offer <token>` here with the `--hubs` and `--slots` this machine gives it.
- A sender whose destination logs in as the farm user gets no ask either.
  That login runs `lym farm entry`, which serves no hub, and `lym peer offer` on a machine whose record is not in own-user mode names no other user.
  Its cause says that this machine runs no hub of a machine that serves under a farm user.
  The way forward is to send that hub's runs from a machine with no farm user.
- A peer revoked here gets no further session: each of its hub loops ends at its next redial, through `open`'s read of `Senders`,
  and the policy refuses its leases meanwhile.

A hub's dial loop is the existing `dialer` with a new field `open`, which is nil for a pairing the server stored.
With it set, `pass` calls it in place of dialling candidates and takes the pairing it returns, in memory alone.
`open` reads `OwnUser.Senders` anew first and ends the loop when the sender is no longer in the record.
It then asks `hubs` with the destination it read, so a replaced offer takes effect at the next redial too, and every redial follows the sender's switches.
A hub no longer listed ends the loop through `errHubUnlisted`.
A session under way is left to end by itself, so its active run finishes.
The wait between passes, the redial floor, the Hello and the runs are the loop's own, unchanged.
`replaceCandidates` ignores the caller's list on such a dialer.

`openLink` runs `hub <shortname>` and reads the one line of the pairing, bounded at 32 KiB.
It then joins the session's stdin and stdout to one end of a `net.Pipe`, which gives the handshake its deadlines, and returns the other.
Closing the connection ends the ssh process, which the server waits on.
`readLinkPairing` returns the cause of an error envelope, and refuses a pairing that names another peer than the sender or another hub than asked.
A sender could otherwise take another peer's slots, hubs and caches, so this guard has its own test rows.
`checkServable` then applies as for any pairing.

`linkFailure` words a failed login.
A refused key is what a sender gives whose entry still names this machine's earlier mode, or lacks it.
Its way forward is `lym peer offer <sender>` here and `lym peer approve <this machine> --offer <token>` on the sender.
It says that the approval repeats the `--hubs` and `--slots` given there before, since an approval without them replaces both.
A changed host key and an unreachable sender name their own.
The runner's down cause (D5) is its line in the own-user server's log, the one place that machine shows it within this task:
at `Warn` once per episode, and at `Debug` while it repeats.
Each ssh spawn and its end are logged, at `Debug` for the repeated `hubs` ask.

`unboundedWaitFiles` gains `internal/farmserve/link.go`.
`pattern/PATTERN-daemon-wakeups.md` gains a bullet for it:
the loop asks each sender once a minute, at least a second apart, waits by the doubling backoff after a failed ask, and spawns one ssh per ask.

Tests:

- `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub` is tier0, in `connection_test.go`, and adds no measurable time.
  Its rows: the right pairing with the first handshake byte left unread in the reader, another peer, another hub and an error envelope.
- The serve mode takes `-test-hubs-recheck <duration>`, honoured beside `-test-root` alone, so the test waits a second for a new list and not a minute.
- `internal/gatecli/farmlink_integration_linux_test.go` is tier1 and holds the acceptance test of the relay.
  It skips inside a farm run and where the host maps no subordinate ids, by the checks of `requireSubordinateIDs`, which it repeats.
  The sender is `newFarmRig`'s hub, recorded through `hubregistry.Records.Record`, whose record approves the runner with an own-user offer.
  The runner is `lym farm serve -own-user` with a state home, a home and a `PATH` of its own, where `ssh` is `sshkit.ForcedCommand`'s program over `lym peer link` on the sender's state.
  Every call on the sender's side, the forced command's included, runs with a `HOME` of the test's, which holds its authorized keys file.
  In order the test checks:
  `lym peer link` with `hub <shortname>` refuses while `gate.farm.peers` names no peer;
  the runner starts while no hub names it, so only a later ask can find the hub;
  with the runner named, `lym gate farm pair` with no `--ssh` starts the listener and names no setup script;
  the runner connects, and `lym gate test --host farm` sends it a tier run that passes and is recorded under its machine;
  after `SyncLinkLine` wrote the runner's line to the sender's authorized keys, `lym peer revoke` removes it, and a new `lym peer link` is refused.
  The caches of a subordinate id are removed in a cleanup as `TestOwnUserServerConfinesAPeersRun` does.

`PATTERN.md`'s entry becomes this line:

```markdown
- `PATTERN-gate-farm` — Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, both machines approving the hub; only the caller's tree, excludes, builds, toolchain, deps, settings travel; RAM, loopback only, no `/run`, no vsock, no root; forced-command logins; home masked; own-user: subuids. (test) — [background](pattern/PATTERN-gate-farm.md)
```

The background file takes the same rule text and changes its clauses:

- Both machines approve the hub: the sender's `gate.farm.peers` and record, and the server's policy at every lease.
- Forced-command logins: `lym farm entry` and `lym peer link`, with the tests that hold their refusals.
  sshd's own denials rest on sshd(8), held by review alone.
- Dialling out becomes: the server dials the sender or the one pinned loopback port, or holds an outbound SSH session in own-user mode.
- Root steps lie in two scripts, the farm setup script and the peer setup script.

`docs/gate-farm.md`'s own-user section gains how to link such a machine, and `docs/overview.md`'s package lines for `peercli`, `farmserve` and `farmlisten` follow.

**ImpactSummary:** An own-user server, which served only stored pairings until now, reaches every sender its record approves; farm-user servers are unchanged.
