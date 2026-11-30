# Card 16 — gate-farm-pair

**Create:**
- `plan:internal/gatecli#farmPairCmd` -> `func farmPairCmd() *cobra.Command`
- `plan:internal/gatecli#runFarmPair` -> `func runFarmPair(ctx context.Context, out io.Writer, seams pairSeams) int`
- `plan:internal/gatecli#pairSeams` -> `type pairSeams struct`
- `plan:internal/gatecli#ensureFarmToken` -> `func ensureFarmToken(path string, random io.Reader) ([]byte, error)`
- `plan:internal/gatecli#keepFarmServer` -> `func keepFarmServer(farmBinary, binDir string) (string, error)`
- `plan:internal/gatecli#pickListenAddress` -> `func pickListenAddress(written string, held bool, bind func(address string) (net.Listener, error)) (address string, changed bool, err error)`
- `plan:internal/gatecli#writeListenAddress` -> `func writeListenAddress(dirs configengine.Dirs, address string) error`
- `plan:internal/gatecli#startFarmListener` -> `func startFarmListener(location *lymcwd.Location) error`
- `plan:internal/gatecli#renderStartScript` -> `func renderStartScript(pairing farmwire.Pairing) string`
- `plan:internal/gatecli#renderInstallProgram` -> `func renderInstallProgram(pairing farmwire.Pairing) string`
- `plan:internal/gatecli#renderPairCommand` -> `func renderPairCommand(pairing farmwire.Pairing) string`
- `plan:internal/gatecli#TestEnsureFarmToken` -> `func TestEnsureFarmToken(t *testing.T)`
- `plan:internal/gatecli#TestPickListenAddress` -> `func TestPickListenAddress(t *testing.T)`
- `plan:internal/gatecli#TestWriteListenAddress` -> `func TestWriteListenAddress(t *testing.T)`
- `plan:internal/gatecli#TestRenderPairCommand` -> `func TestRenderPairCommand(t *testing.T)`
- `plan:internal/gatecli#TestStartScriptInstallsAndStartsTheServer` -> `func TestStartScriptInstallsAndStartsTheServer(t *testing.T)`
- `plan:internal/gatecli#TestFarmPair` -> `func TestFarmPair(t *testing.T)`

**Edit:**
- `internal/gatecli#farmCmd`
- `internal/gatecli/doc.go`

**Uses:**
- `internal/gatecli#farmCandidates`
- `internal/gatecli#farmPaths`
- `internal/gatecli#farmTokenPath`
- `internal/gaterun#FileSHA256`
- `internal/selfexec#FarmBinary`
- `internal/farmlisten#Run`
- `internal/farmlisten#ReadState`
- `internal/farmwire#Pairing`
- `internal/farmwire#HandshakeVersion`
- `internal/gateslot#FarmEnabledKey`
- `internal/gateslot#FarmListenKey`
- `internal/testkit/lymbin#BuildFarm`
- `internal/testkit/lymbin#InstallFarm`
- `internal/testkit/lymbin#StartFarm`

**Intent:** Add `lym gate farm pair` (D2, D6), operator audience, mounted in `farmCmd`.
`runFarmPair` resolves the hub and loads the gate config.
Outside every hub it refuses naming running it from a directory inside the hub's worktrees, as `listen` does (card 15).
On a hub whose `gate.farm.enabled` is false, the template's default, it refuses naming `lym config gate --set farm.enabled=true` from the prime as the way forward.
It then looks up the `lymfarm` beside `lym` through `selfexec.FarmBinary`; a `lymfarm` missing there refuses naming `go run ./tools/deploy` as the way forward, before any file is written.
`ensureFarmToken` then creates the hub's token, 256 random bits written as 64 hex digits, mode 0600, at `farmTokenPath` when none exists, and returns the existing one otherwise (one token per hub, D2).
`keepFarmServer` copies that `lymfarm` into the hub's farm directory, `lymdirs.FarmServerBinDirName`, under its SHA-256 from `gaterun.FileSHA256`, and returns the digest.
`held` is true when the state `farmlisten.ReadState` reads holds a live pid and an address string equal to the written `gate.farm.listen`, the form the listener records as given (card 13).
`pickListenAddress` keeps a written `gate.farm.listen` that is held, and one whose port it can bind;
for an empty one, or one whose port another program holds, it binds `0.0.0.0:0`, keeps the port the kernel gave and returns `0.0.0.0:<port>` as changed.
`writeListenAddress` writes a changed address to the machine layer with `configengine.Set` under `gateslot.FarmListenKey`, never a host name or one LAN address (D6); a written port another program held is thus replaced with a new free port.
`startFarmListener` starts `lym gate farm listen` detached unless `farmlisten.ReadState` shows a live listener on the address: it names the binary through `selfexec.LymBinary`, detaches with `proc.Detach`, logs the spawn with `logger.Info`, starts it with its stderr appended to the listener log and reaps it with `proc.Reap`; the listener registers itself (card 15).
A listener live on an old address is ended through `runproc.EndRole` with `runproc.RoleFarmListener` before the new one starts.
The pairing is the hub's short name (`fabricengine.ReadShortname`), the token, the digest, `farmwire.HandshakeVersion`, `lymdirs.FarmInstallDir` and the candidates from `farmCandidates` over the port.
`renderStartScript` renders the fixed bash start script: it holds the pairing as one quoted JSON document and runs `exec <install dir>/lymfarm serve` with the pairing on its stdin, never in argv (D2, D11).
`renderInstallProgram` renders the bash program the command pipes in: it strips carriage returns, creates the pairing's install directory root-only (mode 0700) when it is missing, and writes the start script to `start-<hub>` there with mode 0700, and does not run it.
`renderPairCommand` renders the one PowerShell command the operator pastes on Septim, in this order (D2):
it first pipes the install program into `wsl -d Ubuntu -u root --`, which returns once the start script is written;
it then creates a desktop shortcut named by the hub whose target is exactly `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>`;
and last it runs that exact target once, which starts the farm as the shortcut later does.
Fetching a missing server, the probe and the kept previous binary are farm-pair-bootstrap's.
The token, digest and candidates travel only inside the piped start script, never in the shortcut (D2's bound).
A farm already running keeps the pairing it holds: the pasted command's start exits naming the running server's pid and the `kill` step (card 11), and `pair`'s output says so beside the command, so a changed port or token reaches the farm once that server is stopped and the shortcut started.
`pairSeams` holds the hub-resolution directory, the random reader, the bind function, the farm-binary lookup and the listener start; production fills each, and a nil field means production's.
`runFarmPair` prints the command and answers an ok envelope with the hub, the listen address, the digest and whether the address changed.
Bound: pair writes only the machine layer's `gate.farm.listen`, the token and the kept binary, and starts only the hub's listener; what a pasted command grants is D5's token, which lets its holder run commands on Septim, and PowerShell history may keep it.
`gatecli`'s doc.go `# Farm` section gains `pair`.

Tests:
`TestEnsureFarmToken`, tier0: a first call writes 64 hex digits mode 0600 from the reader, and a second call returns the same token without reading.
`TestPickListenAddress`, tier0, D6's criterion: an empty written address yields `0.0.0.0` with a kernel port and changed; a written address whose port is free is kept; a written address the hub's listener holds, `held` true, is kept without a bind; one whose port the test holds with `held` false yields a new port and changed; no result names a host name or a loopback address.
`TestWriteListenAddress`, tier0, D6's criterion that pair writes the wildcard address: over `t.TempDir` config dirs with both `Anchor` and `Board` set and the gate template at the board's `_lym/config/gate.yaml`, it writes `0.0.0.0:41234` and reads back, through `gateslot.LoadConfig`, `Farm.Listen` equal to it from the machine file.
`TestRenderPairCommand`, tier0, D2's criterion: for a pairing with the longest candidate list `farmCandidates` gives on a host with many addresses, the shortcut target in the rendered command is exactly `wsl -d Ubuntu -u root -- bash /var/lib/lymfarm/start-<hub>`, the target and every part of the command outside the piped install program hold no token, digest or candidate, and the token appears only inside the piped start script; no candidate in it is a loopback address;
the shortcut's creation comes after the pipe, and the command ends with the run of the target.
They add about 0.1 s to one tier0 run.
`TestStartScriptInstallsAndStartsTheServer`, tier1, runs the start script as the Constraints ask, without the `wsl` prefix, against an install directory the test names:
it installs `lymfarm` with `lymbin.InstallFarm`, runs `farmlisten.Run` on a loopback port, renders the install program for a pairing naming that directory and port, adds a carriage return to every line,
and runs it with `bash` from the test, waiting for it to exit; the program starts no server, so it runs outside the namespace.
It asserts `start-<hub>` exists mode 0700 with no carriage return and that no server started.
It then runs `bash <dir>/start-<hub>` through `lymbin.StartFarm` as the target's run, and asserts that the server reaches the listener, whose state holds the farm, and that the server's command line, read from `/proc/<pid>/cmdline`, holds no token.
A row with the install directory missing asserts the program creates it mode 0700.
`TestFarmPair`, tier1, in a `hubforge` hub with `lym` and `lymfarm` copied into one directory:
a run from a temp directory outside every hub refuses naming a hub directory;
a hub with the template's config refuses naming `lym config gate --set farm.enabled=true`;
with `gate.farm.enabled` set, a `lym` with no `lymfarm` beside it refuses naming `go run ./tools/deploy` and writes no token file;
a hub with the key set pairs, writing `gate.farm.listen` as `0.0.0.0:<port>` to the machine layer, the token mode 0600, the kept binary under its digest, and a live listener in status;
a second pair keeps the token, the address and the listener's pid;
after the test writes another free address to the machine layer, a third pair ends the old listener, whose pid is gone, and status shows a live listener on the new address.
At cleanup it ends the listener through `runproc.EndRole`.

**ImpactSummary:** Adds the pair leaf to the farm group; it writes one machine-layer key and files under the hub's never-tracked farm directory, and no existing verb changes.
