# Card 4 — start-word

**Create:**
- `plan:internal/gatecli#hubFarmPairing` -> `func hubFarmPairing(location *lymcwd.Location, peer, digest string, candidates []string) (farmwire.Pairing, error)`
- `plan:internal/testkit/sshkit#ForcedCommand` -> `func ForcedCommand(tb testing.TB, installed string, command ...string) (pathEntry string)`

**Edit:**
- `internal/gatecli#newFarmPairing` -> `func newFarmPairing(hubName, peer, origin string, token []byte, digest string, candidates []string) farmwire.Pairing`
- `internal/gatecli#startFarmOverSSH`
- `internal/gatecli#runFarmStart`
- `internal/gatecli#farmStartCmd`
- `internal/gatecli#TestNewFarmPairing`
- `internal/gatecli#TestFarmStartRepinRefuses`
- `internal/gatecli/farmdoc.go`
- `internal/lymdirs#FarmStartScriptPrefix`
- `internal/lymdirs#FarmStartLogSuffix`
- `internal/lymdirs#FarmFetchPrefix`
- `internal/lymdirs#FarmInstallDir`
- `internal/lymdirs#FarmServerLockName`
- `internal/lymdirs#FarmPreviousServerName`
- `internal/gatecli#sshStartBound`
- `internal/gatecli#listenerLeaser.Farm`
- `internal/gatecli#TestFarmPair`
- `internal/farmlisten#hub.newRelay`
- `internal/farmlisten#State.DownReason`
- `internal/farmlisten#buildCause`
- `internal/farmlisten#hub.serveBootstrap`
- `internal/farmlisten#TestLeaseOfAFarmOfAnotherProtocolIsRefused`
- `internal/farmlisten/doc.go`
- `internal/farmserve#updater.swap`
- `internal/farmserve/doc.go`
- `internal/farmserve_test#pairingJSON`
- `internal/farmserve_test#pairingJSONFromPeer`
- `internal/farmwire/pairing.go`
- `internal/farmwire/doc.go`
- `internal/testkit/lymbin/lymbin.go`
- `internal/testkit/lymbin/farm_linux.go`
- `internal/testkit/sshkit/doc.go`
- `cmd/lym#runFarm`
- `cmd/lym#farmServeOptions`
- `pattern/PATTERN-lym-release.md`
- `pattern/PATTERN-test-isolation.md`
- `docs/gate-farm.md`
- `docs/overview.md`

**Delete:**
- `internal/gatecli#farmSSHCommand`
- `internal/gatecli#renderFarmStartProgram`
- `internal/gatecli#farmStartScriptPath`
- `internal/gatecli#startFetchSeconds`
- `internal/gatecli#startScriptRun`
- `internal/gatecli#renderStartScript`
- `internal/gatecli#renderInstallProgram`
- `internal/gatecli#TestStartScript`
- `internal/gatecli#runInstallProgram`
- `internal/gatecli#startScriptRig`
- `internal/gatecli#newStartScriptRig`
- `internal/gatecli#startScriptRig.start`
- `internal/gatecli#startScriptRig.installed`
- `internal/gatecli#startScriptRig.requireInstalled`
- `internal/gatecli#requireNoFetch`
- `internal/gatecli#holdRelease`
- `internal/gatecli#releaseSerial`
- `internal/gatecli#refusedRelease`
- `internal/gatecli#refusedReleases`
- `internal/gatecli#waitExit`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/farmwire#Handoff`
- `internal/gatecli#requireMode`
- `internal/gatecli#writeExecutable`

**After:**
- `3-package-probe-word`

**Intent:** Start the farm's server with the word `start` in place of a bash program, and retire the start script (D5).

`startFarmOverSSH` logs in with `peerengine.SSHCommand` and the chosen peer's key, and sends `start` with a `farmwire.Handoff` on stdin.
The handoff holds the pairing, its handshake version and `gate.farm.slots`.
The token so still travels on the encrypted connection's stdin alone.
Its outcome line holds the line the entry prints, which names the log on the farm machine.
A failure goes through `entryFailure`.
`hubFarmPairing` gathers what a pairing names: the hub's short name, its origin without credentials, this machine's name, the token,
the build digest and the candidates it is given.
`startFarmOverSSH` calls `farmCandidates` itself and passes the result.

This machine's peer key lies in the credential directory, which no tent may read.
So `runFarmStart` refuses inside a tent before it reads anything else, through `hubgeom.RefuseHubDaemonInTent` with `farmStartFromHost`,
where a tented call with a live listener started the server until now.
`startFarmInBackground` already refuses there.
The two tent refusals further down `runFarmStart`, for `--repin` and for a hub with no live listener, can no longer be reached and go.
`TestFarmStartRepinRefuses` keeps its in-tent row, whose texts the new refusal holds too, and adds no time.

The start script goes, and with it what it did on the farm machine:

- It fetched the hub's bare `lym` from the listener.
  The farm's `lym` now comes from the peer setup script and then only from a signed release a connected caller pushes.
- It chose between the installed, the previous and a fetched server.
  The forced command is the installed `lym` itself, so one that cannot run answers no login at all.
  The way forward is then the peer setup script, which installs the operator's `lym` again.
- A swap that fails its start probes is still undone by the server, in `restorePrevious`.

`TestStartScript` and the helpers it alone uses go from `pair_integration_linux_test.go`, which keeps `TestFarmPair`.
Where its subtests go:

- The start with no server, the reuse, the fetch, the digest, the next candidate and the refused build cases are dropped with the fetch.
- The cases over a failed probe, a stored release and a previous release are dropped with the script's choice of server.
- The probe that fails on the machine stays covered by `farmserve`'s probe tests, whose error `farm serve` writes to the start's log.
- The start in a session of its own with its output in a log is covered by `TestFarmEntryServesItsCommandWordsAlone`.

`requireMode`, `writeExecutable` and `captureStderr` stay, since other tests use them.

The bootstrap request, `lym farm refuse-release`, the kept builds under `lymfarm-bin` and the pairing's `sha256` stay as they are.
They are frozen parts of `farmwire`, and no decision of this task removes them.
`internal/lymdirs`'s comments on the start names say that the farm entry writes the log, and that `FarmFetchPrefix` names what an earlier build left.

Four messages promise that a pairing or a start brings the farm this hub's build, which the fetch did.
They are `hub.newRelay`'s protocol refusal, `State.DownReason`'s, `buildCause` and the refusal in `listenerLeaser.Farm` of a farm that names no peer.
Each now names the two ways a farm's `lym` changes: a newer signed release,
or the operator's newer `lym` on the farm machine and a run of its peer setup script there.
`TestLeaseOfAFarmOfAnotherProtocolIsRefused` expects the peer setup script in place of `lym gate farm pair`.

Every other comment, doc and pattern text that names the start script follows, found with `grep -rni "start script"` over `cmd`, `internal`, `pattern` and `docs`.
In `farmwire`, and at the `keepsOwn` line of `updater.swap`, the start script is that of an earlier build, for which the frozen parts stay.
`pattern/PATTERN-lym-release.md` drops the clause `TestStartScript` held and the two exceptions that rest on the script and its fetch.
In their place it says that a farm's first `lym` is the operator's own, which the peer setup script installs.
Its rule stands as it is, and so does its line in `PATTERN.md`.
`pattern/PATTERN-test-isolation.md` says that a farm server is started through `lymbin`, or by the farm entry a test drives.

`sshkit.ForcedCommand` writes an `ssh` program that stands in for sshd with a forced command.
A call with `-G` goes to the ssh at `installed` with an empty config, as `Isolated`'s does.
Any other call drops the options and the destination, joins the remaining words into `SSH_ORIGINAL_COMMAND`, sets `SSH_CONNECTION` and execs the command given.
It answers nothing by itself.

`TestFarmPair`, tier1, gains a step that drives the sender's start through the real entry.
The hub listens on `127.0.0.1`, so that address is the pairing's one candidate.
The forced command is the installed `lym farm entry <this machine's name>` with `-test-root`, the probe flags and a policy that approves that name for the hub's origin.
It runs inside `unshare --user --map-current-user --mount --keep-caps`, which gives the server the namespaces `lymbin.StartFarm` gives one.
`gate.farm.slots` is 3, and `lym gate farm start` must leave the listener holding a farm of the chosen peer that offers 3 slots.
A wrong word, a bare pairing and a lost slot count each fail it.
The test ends the detached server by its pid file in a cleanup.

`TestNewFarmPairing` passes its candidates straight in.
`farmdoc.go`, `docs/gate-farm.md` and `docs/overview.md` drop the start script, the fetch and the fallback order, and describe the entry's start.

**ImpactSummary:** `lym gate farm start`, pair and the background start reach only farm machines whose peer setup script ran; about 900 lines go.
