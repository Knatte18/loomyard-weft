# Card 7 — pinned-forward

**Create:**
- `plan:internal/lymdirs#PeerForwardsDirName` -> `const PeerForwardsDirName = "forwards"`
- `plan:internal/peerengine#ClaimForward` -> `func ClaimForward(dirs Dirs, peer string, port int, hub string) (release func(), err error)`
- `plan:internal/peerengine_test#TestAForwardClaimedByOneHubNamesItToAnother` -> `func TestAForwardClaimedByOneHubNamesItToAnother(t *testing.T)`
- `plan:internal/gatecli#askFarmPort` -> `func askFarmPort(ctx context.Context, peer, destination, origin string) (int, error)`
- `plan:internal/gatecli#peerForward` -> `func peerForward(location *lymcwd.Location, peer, destination, listen string) farmlisten.Forward`

**Edit:**
- `internal/farmlisten#Forward`
- `internal/farmlisten#ForwardState`
- `internal/farmlisten#Options`
- `internal/farmlisten#Run`
- `internal/farmlisten#hub`
- `internal/farmlisten#hub.greet`
- `internal/farmlisten#hub.keepForward` -> `func (h *hub) keepForward(ctx context.Context, forward Forward)`
- `internal/farmlisten#hub.runForward` -> `func (h *hub) runForward(ctx context.Context, forward Forward, port int, lifecycle bool) (held bool, cause string)`
- `internal/farmlisten#hub.setForward` -> `func (h *hub) setForward(peer string, port int, held bool, cause string)`
- `internal/farmlisten#hub.giveUpForward` -> `func (h *hub) giveUpForward(peer, cause string)`
- `internal/farmlisten#hub.drainingWithForward`
- `internal/farmlisten#forwardCause`
- `internal/farmlisten_test#TestRunKeepsItsForwardSession`
- `internal/farmlisten/doc.go`
- `internal/gatecli#farmForwardCommand` -> `func farmForwardCommand(ctx context.Context, keyPath, destination, listen string, port int) *exec.Cmd`
- `internal/gatecli#awaitFarmForward` -> `func awaitFarmForward(ctx context.Context, paths farmlisten.Paths, peer, destination string) (int, error)`
- `internal/gatecli#startFarmOverSSH`
- `internal/gatecli#runFarmListen`
- `internal/gatecli#farmListenCmd`
- `internal/gatecli#farmCandidates`
- `internal/gatecli#TestFarmForwardCommand`
- `internal/gatecli#TestFarmCandidates`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli/farmdoc.go`
- `docs/gate-farm.md`
- `docs/overview.md`
- `pattern/PATTERN-daemon-wakeups.md`

**Extends:**
- `internal/lymdirs/doc.go`
- `internal/peerengine/doc.go`
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `internal/farmwire#RedialBackoffCeiling`
- `internal/lock#TryAcquireWriteLock`
- `internal/farmlisten_test#connectFarm`
- `plan:internal/testkit/sshkit#ForcedCommand`

**After:**
- `3-package-probe-word`
- `4-start-word`
- `6-listener-link-per-peer`

**Intent:** Under `gate.farm.transport: ssh`, forward the loopback port the serving machine pins for the hub, asked with the word `port` before each forward (D5).

`Options.Forward` becomes `Forwards []Forward`, one per peer reached over SSH.
A `Forward` gains three fields:

- `Peer`, the peer whose link it carries;
- `Port func(ctx) (int, error)`, which asks the farm machine for the pinned port;
- `Claim func(port int) (release func(), err error)`, which takes this machine's one claim on that port.

`Command` takes the port.
`ForwardState` gains `Port`, 0 while none is known.

Each round of `keepForward` asks the port, takes the claim, runs the session and gives the claim back when it ends.
A failed ask or claim is a session that held no forward, and its error is the link's cause as it stands.
It counts, waits and doubles as a failed session does today.
`runForward` marks the claim's port in the record.
After its capped count of sessions in a row that held none, `keepForward` marks the forward as given up and goes on trying at the ceiling wait.
A session whose forward holds clears the mark.
`drainingWithForward` drains for given-up forwards only while the listener holds no farm,
every forward it keeps is given up, and no link is redialing or awaiting its first dial.
A listener with a peer that dials in by itself never drains for a forward.
So one unreachable peer never cuts another's runs.
While another peer's farm is held, or another link redials or awaits its first dial, the listener stays,
and the forward comes back by itself once the farm machine answers again.

`forwardCause` drops the advice to pick another listen port, which no longer decides the forward.
When ssh names a remote port forwarding that failed or was refused,
its way forward is a run of the serving machine's peer setup script since that machine accepted the hub.
When the script has run since, it is to end the process there that holds the port the cause names.

`greet` answers a farm with the loopback candidate of its own link's forward only when that link keeps one and its recorded port is above 0,
and otherwise with `Options.Candidates`.
The input that needs the second: a hub switched from `direct` to `ssh`, whose farm dials a stored direct address before the first `port` ask succeeds.
`farmCandidates` so loses its SSH branch and lists the addresses a direct dial takes.
`awaitFarmForward` reads the link of the given peer and returns the port it holds.
It compares the destination of that link's own `Forward` record directly and no longer calls `State.ForwardDestination`, so card 8's delete builds.
`startFarmOverSSH` names `127.0.0.1:<port>` as the pairing's one candidate.

`farmForwardCommand` builds `-R <port>:<listener host>:<listener port>` with no listen host.
`ssh` then asks sshd for the host name `localhost`, which `permitlisten="localhost:<port>"` admits.
It runs the word `forward` and keeps `ExitOnForwardFailure` and the keepalive options, through `peerengine.SSHCommand`.
`askFarmPort` runs `port <origin>` with the hub's origin stripped of credentials.
It accepts only a number from `lymdirs.PeerPortFirst` to `PeerPortLast`, and words a failure through `entryFailure`.
An answer outside that range names the farm machine's `lym` as of another build, and its peer setup script as the way forward.

Two hubs of this machine that name one origin share the pinned port.
`ClaimForward`, in `internal/peerengine/claim.go`, takes a lock file per peer and port under `peers/forwards/` in the user state directory.
Beside it, it records the hub that holds the lock, through `internal/state`.
A claim that finds the lock held refuses naming that hub.
Its way forward is to leave the farm to that hub, or to end its listener by turning `gate.farm.enabled` off there.
The kernel frees the lock with its holder, so no stale claim stays.

Tests:

- `TestAForwardClaimedByOneHubNamesItToAnother` is tier0 in `internal/peerengine`.
  A second claim names the first hub and succeeds once the first is released.
- `TestRunKeepsItsForwardSession`, tier1, gives its rows a `Port` and a `Claim` and checks the recorded port.
  Two rows are new: a port ask that fails, and a claim another hub holds, each recorded as the cause.
  In the holding row a farm end dials in through `connectFarm`, and the candidates frame it reads must name `127.0.0.1:<port>` alone.
  A subtest keeps two peers' forwards, one that holds and one that ends, and reads each through `State.For`.
- `TestFarmPair`, tier1, gains a step on the SSH transport over a forced command of its own:
  `sshkit.ForcedCommand` over the installed `lym farm entry <this machine's name>` with `-test-root`, the probe flags
  and a policy that approves that name for the hub's origin.
  It serves `port` and `forward` and starts no server.
  `lym gate farm replace-listener` starts a listener whose record must show the forward up on the port that policy pins.
  It covers the word `port`, the origin sent, the range check and the word `forward` against the real entry.
- `TestFarmForwardCommand` expects `42100:127.0.0.1:41000` and its like, the word `forward` last and the peer's key.
- `TestFarmCandidates` drops its two SSH rows.

The tier0 changes add under 0.1 seconds.
The docs say that the port is the serving machine's, and drop the advice on a taken forward port.
`pattern/PATTERN-daemon-wakeups.md`'s bullet on the forward says that the sessions go on at the ceiling wait after the capped count.

**ImpactSummary:** Only a machine on the SSH transport changes; it reaches a farm only after that machine's peer setup script ran since it accepted the hub.
