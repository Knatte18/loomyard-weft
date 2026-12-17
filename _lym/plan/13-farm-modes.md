# Card 13 — farm-modes

**Create:**
- `internal/farmserve/modes.go`
- `plan:internal/farmserve#Host` -> `type Host struct`
- `plan:internal/farmserve#ModeArgs` -> `func ModeArgs(args []string) ([]string, bool)`
- `plan:internal/farmserve#RunMode` -> `func RunMode(host Host, args []string) int`
- `plan:cmd/lym#farmHost` -> `func farmHost() farmserve.Host`

**Rename:**
- `cmd/lym/farmownuser.go` -> `internal/farmserve/modesownuser.go`
- `cmd/lym/farm_test.go` -> `internal/farmserve/modes_test.go`
- `cmd/lym/cloexec_unix.go` -> `internal/farmserve/cloexec_unix.go`
- `cmd/lym/cloexec_windows.go` -> `internal/farmserve/cloexec_windows.go`

**Edit:**
- `cmd/lym/farm.go`
- `cmd/lym/farmwatch.go`
- `cmd/lym#main`
- `internal/farmserve/doc.go`
- `docs/overview.md`
- `pattern/PATTERN-cli-cobra.md`

**Uses:**
- `internal/netstate#PeerDirs`
- `internal/selfexec#LymBinary`
- `internal/machinename#Name`
- `internal/buildinfo#IsProduction`

**After:**
- `12-farm-server-seams`

**Intent:** Turn the farm modes into an entry point of the farm server's package, so that `cmd/lym` is thin wiring and the module's tests can serve the same modes from their own binary.

`modes.go` takes from `cmd/lym/farm.go` the mode words and exit codes, the flag parsing of the serve and probe modes with every `-test-` flag, and the serve, probe, run, commands, refuse and entry modes.
`modesownuser.go` is `farmownuser.go` with its package clause and its sources of facts changed.
Each mode's lines, exit codes and order of steps stay as they are, and the long comment on the command lines moves to `RunMode`.

- `ModeArgs` is `farmModeArgs`: it takes the `farm` word and the two bare forms an earlier build starts.
  Its table test `TestFarmModeArgs` moves as `modes_test.go`, a tier0 file, and adds nothing to the run.
- `RunMode` runs one mode and returns the exit code; a helper prints the one `lym farm:` line where `farmFail` ended the process.
  The own-user restart still replaces the process, and only its failure returns.
- `Host` is what the running program hands in:
  `Jobs`, `Languages`, `Floors`, `Production`, and the functions `Lym`, `Machine`, `Peers` and `TempDir`,
  which return the program's path, the machine's name, the peer link's `peerengine.Dirs` and the process's temp directory.
  Those four are functions because a runner's `run` and `commands` modes run where lym's own files are masked: a mode reads a fact only when it needs it, as today.
- `RunMode` calls `UseLanguages(host.Languages)` first.

`cmd/lym/farm.go` keeps `runFarm` and gains `farmHost`.
`runFarm` calls `gitexec.SkipFreeze`, serves `watch` itself through `farmWatchCommand`, since that view is drawn by lym's `statuspane`, and ends the process with the code of `RunMode`.
`farmHost` fills the struct from `gateJobs`, `gateslot.FarmFacts(langtable.Shipped())`, `toolfloor`, `buildinfo`, `selfexec.LymBinary`, `machinename.Name`, `netstate.PeerDirs` and `lymtemp.Dir`.
`main` calls `farmserve.ModeArgs`.

No flag, mode or exit code is added or dropped, so nothing new can be let through.
The `-test-` flags stay bound by the test root flag.

`PATTERN-cli-cobra.md`'s lines on the farm modes and `docs/overview.md`'s tree say that `cmd/lym` hands the facts in and `farmserve` serves the modes.

The tier1 farm tests, which drive a built `lym`, cover the modes unchanged.

**ImpactSummary:** `cmd/lym` loses about 500 lines to the farm server's package; every command line answers as before.
