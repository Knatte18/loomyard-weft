# Card 10 — The prime dobby keeps creel's daemon up while tenting is on

**Create:**
- `plan:internal/beamcli#ensureCreelWhileTenting` -> `func ensureCreelWhileTenting(tentingOn func() (bool, error), start func() error) error`
- `plan:internal/beamcli#TestEnsureCreelWhileTenting` -> `func TestEnsureCreelWhileTenting(t *testing.T)`

**Edit:**
- `internal/beamcli#primeTick`

**Extends:**
- `internal/beamcli/doc.go`

**Uses:**
- `internal/beamcli#ensureSlackRelay`
- `internal/beamcli#TestRestartHubPushers`
- `internal/creelcli#StartHubDaemon`

**Intent:**
D1: while `shuttle.tenting` is on, each prime dobby tick starts creel's daemon when none answers, so a daemon that exited on a binary replace comes back with no host-side creel verb.

`ensureCreelWhileTenting` asks tentingOn for the switch.
Switch on: it calls start, which `primeTick` fills with `creelcli.StartHubDaemon(prime)`; that call starts the daemon only when none answers on its socket.
Switch off: it starts nothing.
A switch that does not read returns its error and starts nothing.
`primeTick` fills tentingOn with a closure reading `shuttle.tenting` from the prime's shuttle config, `shuttleengine.LoadConfig(fabricengine.ConfigDirs(prime), shuttleengine.ConfigSpec().Name)` wrapped by `shuttleengine.TentingUnreadable` on failure, as `hubLogins` reads it, and joins the helper's error into the tick's, beside `ensureSlackRelay`'s.
The dobby runs on the host, so `hubgeom.RefuseHubDaemonFromSession` does not refuse its start.
What it lets through: one more start of a daemon the hub already runs on demand; bounded to the prime's dobby and to the switch being on.

`TestEnsureCreelWhileTenting` is tier0, offline, about 0.1 s, the lowest tier holding the dobby's tests, beside `TestRestartHubPushers`.
It passes a switch reader answering each row's value and a start that counts its calls, as `TestRestartHubPushers`'s `startPusher` records its targets.
Rows: the switch on starts once and returns nil; the switch off starts none and returns nil; a switch that does not read starts none and returns its error.
It holds the acceptance criterion's restart: with tenting on and no daemon answering, a tick starts one.
The config read is shuttle's `LoadConfig`, which shuttle's own tests hold.

`doc.go` lists the creel restart among the prime dobby's tick duties.

**ImpactSummary:** primeTick gains one call to a new helper, and its error joins the tick's; the helper's only caller is primeTick, and with the switch off the tick behaves as today.
