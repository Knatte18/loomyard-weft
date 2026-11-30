# Card 13 — farmlisten-listener

**Create:**
- `internal/farmlisten/doc.go`
- `internal/farmlisten/testmain_test.go`
- `plan:internal/farmlisten#Paths` -> `type Paths struct`
- `plan:internal/farmlisten#NewPaths` -> `func NewPaths(hubScratchDir string) Paths`
- `plan:internal/farmlisten#State` -> `type State struct`
- `plan:internal/farmlisten#Farm` -> `type Farm struct`
- `plan:internal/farmlisten#ReadState` -> `func ReadState(paths Paths) (State, bool, error)`
- `plan:internal/farmlisten#Options` -> `type Options struct`
- `plan:internal/farmlisten#ErrRunning` -> `var ErrRunning error`
- `plan:internal/farmlisten#Run` -> `func Run(ctx context.Context, opts Options) error`
- `plan:internal/farmlisten#TestRun` -> `func TestRun(t *testing.T)`
- `plan:internal/farmlisten#TestServerDialsTheNextCandidateAndFollowsAMovedListener` -> `func TestServerDialsTheNextCandidateAndFollowsAMovedListener(t *testing.T)`

**Extends:**
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`

**Uses:**
- `internal/farmwire#Handshake`
- `internal/farmwire#Mux`
- `internal/gateslot#FarmListenKey`
- `internal/testkit/lymbin#BuildFarm`
- `internal/testkit/lymbin#InstallFarm`
- `internal/testkit/lymbin#StartFarm`

**Intent:** Create `internal/farmlisten` (new), the caller-side listener (D1, D3, D5, D6).
`NewPaths` names the listener's state record, lock and log under `lymdirs.FarmDirName` in the hub's board-level `.lym`.
`Run` takes the listener lock, held for as long as it serves; a held lock returns `ErrRunning`, so a hub has one listener.
It then calls `Options.Register`, which production fills with the runproc registration, and binds `Options.Addr`.
A bind that fails writes the state's cause and returns it: the cause names the address, the error, and `lym gate farm pair` as the way forward, which picks a free port when the written one is held, with `gate.farm.listen` rendered through `configengine.KeyName` from `gateslot.FarmListenKey` (D6).
Once bound it writes the state with its pid and `Options.Addr` exactly as given, never the bound socket's own address, accepts connections, and runs `farmwire.Handshake` as `RoleCaller` with `Options.Token` on each.
The accept loop lives in `internal/farmlisten/accept.go`, which joins `cmd/lym#unboundedWaitFiles` and `PATTERN-daemon-wakeups.md`'s list: it blocks on accept with no timed wake and spawns nothing.
A failed proof closes that connection, logs the remote address without the token through `internal/logger` and prints the same line to stderr.
After the proofs it reads the farm's `Hello`, sends `Candidates` from `Options.Candidates` (D2), records the farm in the state, and holds the connection through a `farmwire.Mux` until it ends, when it drops the farm from the state.
A second connection from a farm machine already held replaces the first, which it closes, so one connection per farm stays held.
`State` holds the pid, the address, the bind cause and the farms; `Farm` holds a farm's machine, build id, protocol version, slot count and since when it is connected.
The state is written with `internal/state`, readable by its owner alone; `ReadState` reports false with no error when none exists, and a key the record does not declare is kept (`PATTERN-tolerant-records`).
`Options` holds the address, the token, the candidates function, the paths, the register function and `farmwire.Timing`.
Taking runs, buffering them and choosing a farm are farm-tier-run's (D4).
`doc.go` states the package; `testmain_test.go` is a support file, `untagged`, whose `TestMain` calls `tmuxkit.Main`.

Tests:
`TestRun`, tier0, over a `t.TempDir` hub scratch directory and loopback, with in-test farm ends driven through `farmwire.Handshake` as `RoleFarm`:
an address a plain `net.Listen` in the test holds writes a state whose cause names the address and `lym gate farm pair` and returns it;
a held listener lock returns `ErrRunning`;
a peer that fails the proof is closed and leaves no farm in the state;
a farm that sends `Hello` is recorded in the state with its machine and slots, and reads a `Candidates` frame with the function's addresses;
a second farm connection with the same machine closes the first, which reads end of stream, and the state holds the farm once;
a farm connection that ends drops the farm from the state.
They add about 0.2 s to one tier0 run.
`TestServerDialsTheNextCandidateAndFollowsAMovedListener`, tier1, is D3's acceptance test with the real modules:
it builds `lymfarm` with `lymbin.BuildFarm`, installs it with `lymbin.InstallFarm` and starts `lymfarm serve` through `lymbin.StartFarm` with a pairing whose candidates are a closed loopback port first and listener A's loopback port second.
Listener A runs `Run` in the test on 127.0.0.1 with a candidates function that names listener B's loopback port.
The test waits, bounded at one minute, for A's state to hold the farm, so the server tried the next candidate after the first refused.
It then starts listener B on its port, stops A, and waits for B's state to hold the farm, which the server reaches with no new pairing.
The server's redial after the loss waits at most the rest of one second from its previous dial's start, so the test waits out no backoff.
Rows on the program's exits follow: a second `lymfarm serve` from the same install directory exits 3 with stderr naming the first server's pid and the `kill` step, and `lymfarm nonsense` exits 2 naming `serve`.
`lymbin.StartFarm` ends the servers at cleanup and checks they exited.

**ImpactSummary:** Adds a new package holding the caller-side listener and its state record, and one declared-loop entry; no existing code calls it yet.
