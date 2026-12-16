# Card 3 — package-probe-word

**Create:**
- `plan:internal/peerengine#SSHProgram` -> `const SSHProgram = "ssh"`
- `plan:internal/peerengine#SSHConnectSeconds` -> `const SSHConnectSeconds = 10`
- `plan:internal/peerengine#Dirs.KeyPath` -> `func (d Dirs) KeyPath(peer string) string`
- `plan:internal/peerengine#SSHCommand` -> `func SSHCommand(ctx context.Context, keyPath, destination string, options []string, words ...string) *exec.Cmd`
- `plan:internal/gatecli#peerKeyPath` -> `func peerKeyPath(peer string) (string, error)`
- `plan:internal/gatecli#entryFailure` -> `func entryFailure(what, destination string, target sshTarget, err error, printed string) error`
- `plan:internal/gatecli#errFarmUnasked` -> `var errFarmUnasked = errors.New("this machine has no approved peer at that destination, so it holds no key the farm machine takes")`

**Edit:**
- `internal/gatecli#sshProgram`
- `internal/gatecli#sshConnectSeconds`
- `internal/gatecli#sshAliveSeconds`
- `internal/gatecli#sshAliveCount`
- `internal/gatecli#errFarmKeyRefused`
- `internal/gatecli#sshRefusal`
- `internal/gatecli#probeFarmPackages` -> `func probeFarmPackages(ctx context.Context, peer, destination string, target sshTarget, packages []string) ([]string, error)`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#answeringSSH`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli/farmdoc.go`
- `docs/gate-farm.md`

**Delete:**
- `internal/gatecli#farmPackagesProbeHeader`
- `internal/gatecli#renderPackagesProbe`
- `internal/gatecli#lackingPackages`
- `internal/gatecli#TestLackingPackages`

**Extends:**
- `internal/peerengine/doc.go`

**Uses:**
- `internal/peerengine#peerKeyFileName`

**After:**
- `1-farm-entry`
- `2-peer-setup-script`

**Intent:** Have `lym gate farm pair` ask the farm machine for lacking packages with the word `packages`, logged in with this machine's key for the peer (D5).

`SSHCommand`, in `internal/peerengine/ssh.go`, builds every ssh login to a peer.
It sets `-i <key>` with `IdentitiesOnly=yes`, `BatchMode=yes`, `ConnectTimeout` and `StrictHostKeyChecking=accept-new`.
The caller's options follow, then `--`, the destination and the words.
Its callers log the spawn.
gatecli's four ssh constants take peerengine's values, so both ends of the keepalive read one number.

`peerKeyPath` resolves `Dirs.KeyPath` from `peerengine.UserDirs`.
`probeFarmPackages` runs `packages <name>…` and returns the printed names that it asked for, in the order asked.
It keeps the bound `sshStartBound`.

`entryFailure` words a failed login for every command word:

- exit 255 goes to `sshRefusal`, as today;
- exit 2, the farm modes' usage exit in `cmd/lym/farm.go`, is judged ahead of the `lym farm:` line.
  It names an installed `lym` older than the farm entry, whose unknown-mode line has another farm mode as its way forward.
  The two ways past it are a signed release of this build or later, and a run of the farm machine's peer setup script with the operator's `lym` of this build.
  The input is a sender on an earlier release that pushes it to a server running the operator's hand-installed `lym`, which reports no running release;
- an exit whose stderr holds the farm modes' `lym farm:` line carries that line, which names its way forward;
- any other exit names the operator's run of the peer setup script on the farm machine.
  The input is a forced command whose installed `lym` is missing, cut short or crashes, which prints no such line.

A farm machine whose peer setup script has not run yet holds no line for the peer key, so it refuses the login with exit 255.
`sshRefusal`'s refused key names `lym peer approve` for this machine on the farm machine and then its peer setup script.
It no longer names `lym gate farm pair`'s script or an ssh agent, since this machine's peer key has no passphrase.

`runFarmPair` asks only when a peer is chosen and `--ssh` names no other machine than that peer's.
Otherwise it holds no key to log in with, so `probeErr` is `errFarmUnasked`, `farm_trusts_key` stays null and the setup script is named to run.
The peer cause or the other-peer line then says why nothing starts, as today.
The input that reaches it is a first pairing before any approval.

Tests:

- `TestLackingPackages` in `farm_test.go` is dropped: the farm machine now judges what it lacks,
  and `TestFarmEntryServesItsCommandWordsAlone` covers a held, a provided and a missing name.
- `answeringSSH`'s program answers a command line that holds the word `packages` with the content of its answer file, and refuses every other as today.
- `TestFarmPair` writes the lacking names to that file, `tmux` and then nothing, and keeps each of its checks.
  Its check of the first pairing still finds the farm machine unreachable, because the hub's peer is approved there.

`farmdoc.go` and `docs/gate-farm.md` say which key logs in, that a pairing with no chosen peer asks nothing,
and what a machine without the peer setup script answers.

**ImpactSummary:** One ssh login of `lym gate farm pair` changes key and command; a farm machine answers it only after its peer setup script ran.
