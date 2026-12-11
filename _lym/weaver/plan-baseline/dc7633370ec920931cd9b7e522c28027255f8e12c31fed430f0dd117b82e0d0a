# Card 10 — The prime dobby keeps creel's daemon up while tenting is on

**Create:**
- `plan:internal/beamcli#ensureCreelWhileTenting` -> `func ensureCreelWhileTenting(prime *lymcwd.Location) error`
- `plan:internal/creelcli#ErrDaemonNotSpawnedUnderTest` -> `var ErrDaemonNotSpawnedUnderTest error`

**Edit:**
- `internal/beamcli#primeTick`
- `internal/beamcli#TestHubDobbyDeps_PrimeTickEnsuresRelay`
- `internal/creelcli#spawnDaemon`
- `internal/beamcli/doc.go`
- `internal/creelcli/doc.go`
- `docs/overview.md`

**Uses:**
- `internal/beamcli#ensureSlackRelay`
- `internal/beamcli#startCreelDaemon`
- `internal/creelcli#StartHubDaemon`
- `internal/shuttleengine#LoadConfig`
- `internal/shuttleengine#TentingUnreadable`
- `internal/configengine#Set`

**Intent:**
D1: while `shuttle.tenting` is on, each prime dobby tick starts creel's daemon when none answers, so a daemon that exited on a binary replace comes back with no host-side creel verb.

`ensureCreelWhileTenting` lies in `internal/beamcli/dobbyprime.go`, beside `primeTick`, since its neighbour `ensureSlackRelay`'s file `dobbydeps.go` is ratcheted in `cmd/lym/filelength_test.go` and may only shrink.
It reads `shuttle.tenting` from the prime's shuttle config itself, `shuttleengine.LoadConfig(fabricengine.ConfigDirs(prime), shuttleengine.ConfigSpec().Name)` wrapped by `shuttleengine.TentingUnreadable` on failure, as `hubLogins` reads it.
Switch on: it calls `creelcli.StartHubDaemon(prime)`, which starts the daemon only when none answers on its socket.
Switch off: it starts nothing.
A switch that does not read returns its error and starts nothing.
`primeTick` calls it with the prime and joins its error into the tick's, beside `ensureSlackRelay`'s.
The dobby runs on the host, so `hubgeom.RefuseHubDaemonFromSession` does not refuse its start.
What it lets through: one more start of a daemon the hub already runs on demand; bounded to the prime's dobby and to the switch being on.

`TestHubDobbyDeps_PrimeTickEnsuresRelay` (tier1, `internal/beamcli/dobbydeps_integration_test.go`) gains assertions over the real hub it already builds, so no stand-in replaces shuttle's config or creel's start:
with `shuttle.tenting` set on through `configengine.Set` and no creel daemon answering, the prime's tick returns an error matching `creelcli.ErrDaemonNotSpawnedUnderTest` through `errors.Is`, which `spawnDaemon` returns under go test (`internal/creelcli/spawn.go:62-63`);
with `shuttle.tenting` off the tick returns no such error;
with the daemon started in process through `startCreelDaemon` and the switch on, the tick returns no creel error.
It holds the acceptance criterion's restart: with tenting on and no daemon answering, a tick starts one.
`spawnDaemon` wraps its under-test refusal around the new sentinel, so the error keeps its text and gains a type a test can match.
The tick joins its errors with `errors.Join`, which keeps `errors.Is` matching.
The test needs no new top-level test, so the tier0 budget gains nothing from this card.

`doc.go` lists the creel restart among the prime dobby's tick duties, and creelcli's `doc.go` names the sentinel beside the spawn's refusal under go test.
`docs/overview.md`'s beamcli line, which lists the hibernate request and the Slack relay among the prime dobby's tick duties, names the creel daemon restart while `shuttle.tenting` is on.

**ImpactSummary:** primeTick gains one call to a new helper, and its error joins the tick's; the helper's only caller is primeTick, and with the switch off the tick behaves as today; spawnDaemon's refusal under go test gains a sentinel with its text unchanged.
