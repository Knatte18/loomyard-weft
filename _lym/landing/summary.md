# Serve the gate farm from lym itself and retire lymfarm

A gate farm machine ran a separate program, `lymfarm` (`cmd/lymfarm`),
which the hub's machine installed and updated in the farm's WSL2 distribution.
The farm server is now `lym farm serve`, so a machine that is only a farm runs the same binary as every other machine.
`cmd/lymfarm` is gone, and with it every build, install and doc step for it.

## What changes

- `cmd/lym/farm.go` holds the farm modes, with the flags, limits and exit codes `lymfarm` had:
  `lym farm serve`, `lym farm --probe`, `lym farm run <run directory>`
  and `lym farm commands <run directory> <toolchain parent>`.
- The server starts its runners and commands processes, and probes an update, through `farmwire.FarmCommand` (`farm`).
  The start script of `lym gate farm pair` and `lym gate farm start` runs `"$server" farm --probe` and `farm serve`.
- The farm's installed server is `<install dir>/lym` (`lymdirs.FarmServerName`).
- The hub keeps and sends its own lym binary (`selfexec.LymBinary`) wherever it used the `lymfarm` beside it.
  `selfexec.FarmBinary`, `ResolveFarmBinary` and `FarmBinaryName` are removed.
- A signed release carries lym and the plugin alone:
  `lymrelease.Manifest` loses `LymfarmSHA256`, `Parts` and `Machine` lose `Lymfarm`,
  an install no longer replaces a `lymfarm`, and `farmwire.ReleasePartFarm` is removed.
- `tools/deploy` builds and installs lym alone.
- Refusals and log lines that named `lymfarm` now name lym or the farm server.
- The docs, package docs and `PATTERN-*` entries describe the farm as lym serving.

## Design decisions

- **Ahead of the cobra root, not a subtree.** `main` dispatches the farm modes before `newRoot`, as it does for `lym tenter`.
  The farm machine holds no hub, and the run mode is the init of a PID namespace,
  so none of the root's hooks, flags, log setup or exit steps may run there.
- **A paired farm moves over by itself.** A running `lymfarm` takes the hub's lym through its existing update path:
  it probes the binary with a bare `--probe` and restarts as it with a bare `serve … -swapped`.
  lym therefore also runs a bare first argument `serve` or `--probe` as a farm mode.
  The cobra root takes neither as its first argument.
  A lym server restarts in the bare `serve` form too, so a `lymfarm` that a failed update puts back still starts.
- **Where the migrated binary lands.** The old server puts lym at its own path, `<install dir>/lymfarm`.
  The next update keeps that file as `lymfarm.previous`, which the server removes at its first connection,
  and puts the new build at `<install dir>/lym`.
  A start while no server runs fetches the hub's lym to `<install dir>/lym` and leaves `<install dir>/lymfarm` in place.
- **Farm-machine names stay.** The farm user `lymfarm`, `/var/lib/lymfarm`, its lock, pid, previous-server and log files,
  the hub's `lymfarm-bin` directory and the bootstrap request keep their names.
  An old server and a new start script so share one lock, and the move needs no step beyond what a pairing asks.
- **Only the production lym is static.** It is linked statically outside macOS.
  The dev lym is dynamically linked, where `lymfarm` was always static (see below).
- **The update ships a larger binary.** A production lym built before this change measured 95,823,488 bytes,
  against 12,370,525 for `lymfarm`.
  That is within the update protocol's 512 MiB bound.
  No fetch was timed against the start script's 300-second bound.
- **Manifests signed before this change still verify.** The signature covers the manifest's bytes,
  and decoding ignores the old `lymfarm_sha256` key.

## To check by hand

No test runs a real `lymfarm` binary, so these rest on the code and on tests of lym alone.

- **The bare forms** (`farmModeArgs`, `cmd/lym/farm.go`). `TestFarmModeArgs` pins the argument parsing only.
  Check on a farm that still runs `lymfarm` that it takes the hub's lym and connects again.
- **Restoring a `lymfarm`** (`restartAs`, `internal/farmserve/restart_linux.go`).
  A test asserts that a restored server is started with `serve` first.
  Check that a `lymfarm` put back after a failed start of lym serves again.
- **A dev hub's farm** (`lymProgram`, `tools/deploy/main.go`). A farm whose C library cannot run a dev hub's build
  refuses it through its update probe and keeps its own.
  Linking the dev lym statically outside macOS is left to the follow-up `dev-lym-static-farm`.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A revert does not take a farm that runs a lym server back to `lymfarm`.
The reverted hub sends `lymfarm`, which that server probes as `lymfarm farm --probe` and refuses.
The farm then takes no run of the hub until its lym server is stopped on the farm machine and the farm is started again.
A farm that moved over by update, and has taken no update since, also needs `<install dir>/lymfarm` removed.
That file is lym, and the start script runs it because the farm records the reverted build as refused and fetches no copy.
