# Card 15 — gate-farm-listen

**Create:**
- `plan:internal/gatecli#farmCmd` -> `func farmCmd() *cobra.Command`
- `plan:internal/gatecli#farmListenCmd` -> `func farmListenCmd() *cobra.Command`
- `plan:internal/gatecli#runFarmListen` -> `func runFarmListen(ctx context.Context, out io.Writer, candidates []string) int`
- `plan:internal/gatecli#farmCandidates` -> `func farmCandidates(port int, hostname func() (string, error), addrs func() ([]net.Addr, error)) ([]string, error)`
- `plan:internal/gatecli#farmPaths` -> `func farmPaths(location *lymcwd.Location) farmlisten.Paths`
- `plan:internal/gatecli#farmTokenPath` -> `func farmTokenPath(location *lymcwd.Location) string`
- `plan:internal/gatecli#TestFarmCandidates` -> `func TestFarmCandidates(t *testing.T)`
- `plan:internal/gatecli#TestFarmListenAuthenticatesTheFarm` -> `func TestFarmListenAuthenticatesTheFarm(t *testing.T)`
- `plan:internal/gatecli#reflectingClient` -> `func reflectingClient(t *testing.T, address string) error`
- `plan:internal/gatecli#flipConn` -> `type flipConn struct`

**Edit:**
- `internal/gatecli#newCommand`
- `internal/gatecli#statusCmd`
- `internal/gatecli#runStatus`
- `internal/gatecli/doc.go`

**Extends:**
- `docs/overview.md`

**Uses:**
- `internal/farmlisten#Run`
- `internal/farmlisten#ReadState`
- `internal/farmwire#Handshake`
- `internal/runproc#RoleFarmListener`
- `internal/machinename#Hostname`
- `internal/gateslot#FarmEnabledKey`
- `internal/gateslot#FarmListenKey`
- `internal/testkit/lymbin#BuildFarm`
- `internal/testkit/lymbin#InstallFarm`
- `internal/testkit/lymbin#StartFarm`

**Intent:** Mount `lym gate farm` in `internal/gatecli` with its `listen` leaf, and show the listener in `lym gate status` (D1, D3, D5, D6).
`farmCmd` is a group with no audience annotation that prints help on a bare call; `newCommand` adds it.
`farmListenCmd`, `lym gate farm listen`, carries the internal audience: `lym gate farm pair` starts it, and an operator may run it by hand.
`runFarmListen` resolves the hub and loads the gate config, and refuses before it binds anything:
outside a hub, naming running it from a directory inside the hub's worktrees;
with `gate.farm.enabled` false, naming `lym config gate --set farm.enabled=true` from the prime;
with `gate.farm.listen` empty or the token file missing, naming `lym gate farm pair` from the prime, which writes both.
The key names are rendered from `FarmEnabledKey` and `FarmListenKey`.
Otherwise it registers itself under `runproc.HubOwner` at `fabriclayout.RunProcDir` with `runproc.SelfRecord(runproc.RoleFarmListener)` and runs `farmlisten.Run` on the written address with the token, `farmPaths` and the candidates, until SIGINT or SIGTERM.
`farmCandidates` is D2's one candidate seam in production: the host name and every non-loopback address of the machine's up interfaces, each joined with the port, never a loopback address.
`runFarmListen` fills its host-name seam with `machinename.Hostname`, so no `gatecli` file calls `os.Hostname`.
`listen` takes a hidden, repeatable `--candidate <host:port>` flag that replaces that list; it is the seam a test on one machine fills with a loopback address, as D2 says, and `pair` never passes it.
Bound: the flag changes only the addresses the farm is told to dial next; each still has to pass D5's proof with the hub's token, so it lets a caller of `lym` move its own farm and grants nothing else.
`farmPaths` and `farmTokenPath` place the listener's files and the token under `lymdirs.FarmDirName` in `fabriclayout.HubScratchDir`.
`runStatus` adds a `farm` object read through `farmlisten.ReadState`: the address, whether a listener is live, the bind cause when there is one, and each farm with its machine, slots and build id.
Its `Long` text says so, and a listener that cannot bind thus shows its cause naming `lym gate farm pair` (D6).
Bound: `listen` only answers on the written address; every connection must pass D5's proof before it is told anything, and a wildcard address answers on every interface.
`gatecli`'s doc.go gains a `# Farm` section for the group, `listen` and the status object; `docs/overview.md`'s gate section names the farm verbs.

Tests:
`TestFarmCandidates`, tier0, rows: a host with LAN and loopback addresses yields the host name and the LAN addresses each with the port and no loopback address (D6); a host whose addresses are all loopback yields the host name alone; an address listing that fails is returned as an error.
It adds under 0.1 s to one tier0 run.
`TestFarmListenAuthenticatesTheFarm`, tier1, is the D1, D3 and D5 acceptance test, in a `hubforge` hub with `lym` from `lymbin.Build`.
Its first rows pin the refusals: `listen` run from a temp directory outside every hub names a hub directory; in the template's hub it names `lym config gate --set farm.enabled=true`; with the key set and `gate.farm.listen` empty, and then with the address set and no token file, it names `lym gate farm pair`.
The test then sets `gate.farm.listen` to `0.0.0.0` with a free port on the machine layer with `configengine.Set`, writes the hub's token file, starts `lym gate farm listen --candidate 127.0.0.1:<port>`, and starts `lymfarm` through `lymbin.InstallFarm` and `lymbin.StartFarm` with a pairing that names the loopback address and the token, capturing each process's stderr.
Rows, each waiting at most one minute on `lym gate status`:
the farm dials and both ends authenticate, and status lists the farm with its machine and slots;
a server holding a wrong token is refused, status gains no farm, and both processes' stderr names the failed proof and holds neither token;
a listener restarted over a different token file refuses the correct server the same way;
`reflectingClient` connects, reads the listener's raw challenge, sends it back as its own, reads the listener's proof and sends it back as its own, and then reads end of stream with no frame, since the proof of the wrong role fails;
a client with the right token whose `farmwire.Handshake` runs over a `flipConn`, a `net.Conn` that flips one byte of the first frame written after the handshake, has its connection closed by the listener;
and, with the listener stopped and the test holding the written port with its own `net.Listen`, a new `listen` exits and status's cause names the address and `lym gate farm pair`.
At cleanup it ends the processes it started and checks each exited.

**ImpactSummary:** Adds a group and one leaf to the gate tree and a farm object to the status envelope; existing status fields and verbs are unchanged.
