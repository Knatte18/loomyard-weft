# Serve the gate farm from lym itself and retire lymfarm

A gate farm machine used to run a separate program, `lymfarm` (`cmd/lymfarm`), which the hub's machine installed and updated in the farm's WSL2 distribution.
lym now does it all: the farm server is `lym farm serve`, so a machine that is only a farm runs the same one binary as every other machine.
`cmd/lymfarm` is gone, and with it every build, install and doc step for it.

## What changes

- `cmd/lym/farm.go` holds the farm server's modes, with the flags, limits and exit codes `lymfarm` had:
  `lym farm serve`, `lym farm --probe`, `lym farm run <run directory>` and `lym farm commands <run directory> <toolchain parent>`.
  `main` runs them ahead of the cobra root, the way it already runs `lym tenter`.
  The farm machine holds no hub, and the run mode runs as the init of a PID namespace, so none of the root's hooks, flags, log setup or exit steps may run there.
- `farmwire.FarmCommand` (`farm`) is the word every farm mode now opens with.
  The server uses it to start each runner and its commands process, to probe an update and to restart into one.
  The start script `lym gate farm pair` and `lym gate farm start` write uses it too: `"$server" farm --probe` and `exec "$server" farm serve`.
- The farm's installed server is `<install dir>/lym` (`lymdirs.FarmServerName`).
- The hub keeps and sends its own lym binary, found through `selfexec.LymBinary`, wherever it used the `lymfarm` beside it:
  pair's kept copy, the start's kept build and pairing digest, and the listener's update.
  `selfexec.FarmBinary`, `ResolveFarmBinary` and `FarmBinaryName` are removed.
- A signed release names and carries lym and the plugin alone:
  `lymrelease.Manifest` loses `LymfarmSHA256`, `Parts` and `Machine` lose `Lymfarm`,
  an install no longer replaces a `lymfarm`, and `farmwire.ReleasePartFarm` is removed.
- `tools/deploy` builds and installs lym alone; the production lym was already linked statically outside macOS.
- Refusals and log lines that named `lymfarm` or "lymfarm build" now name lym, such as "the farm runs lym build …".
- `docs/gate-farm.md`, `docs/overview.md`, `docs/languages.md`, `docs/sandbox-howto.md`, the package docs and the
  `PATTERN-cli-cobra`, `PATTERN-gate-farm` and `PATTERN-test-isolation` entries describe the farm as lym serving.

## Design decisions

- **Ahead of the root, not a cobra subtree.** The farm modes are dispatched in `main` before `newRoot`, like tenter's command,
  and `PATTERN-cli-cobra` now records `lym farm` beside `lym tenter`.
  A cobra leaf would run the root's persistent hooks inside a runner's fresh namespaces and on a machine with no hub.
- **A paired farm moves over by itself.** A farm that still runs `lymfarm` from an earlier pairing gets the hub's lym through its existing update path:
  the old server probes the binary with a bare `--probe` and restarts as it with a bare `serve … -swapped`.
  lym therefore also runs a bare first argument `serve` or `--probe` as a farm mode; no cobra verb uses either word.
  The old server puts lym at its own path, `<install dir>/lymfarm`, and the next update or start moves it to `<install dir>/lym`.
- **Every farm-machine name a pairing set up stays.** The farm user `lymfarm`, `/var/lib/lymfarm`, its lock, pid, previous-server and log files,
  the toolchain directories, the hub's `lymfarm-bin` directory and the bootstrap request keep their names.
  An old server and a new start script so share one lock, and the move needs no step beyond what a pairing already asks.
- **The update now ships lym.** The deployed lym is 95,823,488 bytes, against 12,370,525 for the `lymfarm` it replaces,
  both measured on this machine's installed builds.
  The update protocol's 512 MiB bound and the start script's 300-second fetch bound cover it.
- **A dev lym reaches the farm as built.** The dev build stays dynamically linked, where `lymfarm` was always static.
  A dev hub whose C library the farm machine lacks sees the farm refuse that build through its probe, naming the cause, and keep the build it runs.
- **Manifests signed before this change still verify.** The signature covers the manifest's bytes, and decoding ignores the old `lymfarm_sha256` key.

## What the tests hold

- `internal/farmwire`: the start-script contract now pins `FarmCommand` beside the frozen modes, and the route test admits `cmd/lym` in place of `cmd/lymfarm`.
- `internal/farmserve`, `internal/farmlisten` and `internal/gatecli`: the farm integration tests install the built lym as the farm server
  and start it as `lym farm serve`, the runner as `lym farm run`, and match the renamed messages.
- `internal/lymrelease` and `internal/farmlisten`: a release installs and verifies with lym and the plugin alone.
- `tools/deploy`: the production and dev lym builds keep their flags.
- Removed with what they tested, each named in its commit's `Loosened-Check` lines:
  the release's `LymfarmDiffers` row and installed-`lymfarm` check, `TestResolveFarmBinary`,
  the deploy's two-program order test and static-farm build test, and pair's refusal of a lym with no `lymfarm` beside it.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A farm that has taken a lym build does not go back to `lymfarm` on a revert:
a reverted hub would send `lymfarm` again, whose probe as `lymfarm farm --probe` fails, so the farm refuses it and the hub's farm stays down until the farm is re-paired.
