# Farm runs get a seccomp filter, a core limit and their own environment

A gate tier run on the farm now inherits a seccomp filter and a core file size of 1.
Its environment is built by the runner and not taken from the caller's session.
A run creates no vsock socket, writes no core dump, logs no commands' output, and keeps every Go cache under the RAM root.

## What changes

- **Seccomp filter.**
  Before its first command the runner sets `no_new_privs` and installs a filter that every process of the run inherits.
  It refuses `socket()` with `AF_VSOCK`, `io_uring_setup`, and every syscall of a non-native ABI, all with `EPERM`.
  It is built for amd64 and arm64 (`sandbox_filter_linux.go`).
  A mount step or the filter failing ends the runner before any command.
- **Core dumps.**
  `lymfarm serve` sets `RLIMIT_CORE` to 1, soft and hard, before it serves, so the server, the runners and every process of a run inherit it.
  The limit is 1 and not 0 because the kernel ignores 0 for a core piped to a helper but aborts any dump at 1.
  The filter keeps the limit there:
  a `setrlimit`, or a `prlimit64` that sets the limit and reads none back, on `RLIMIT_CORE` returns 0 without running.
  A `prlimit64` that sets it and asks for the old value fails with `EPERM`, so no caller reads an old limit that was never written.
  A command running `ulimit -c 0` therefore succeeds and leaves the limit at 1.
- **Environment.**
  The caller (`internal/gatecli`) sends the environment its gate builds for the tier, and leaves out every entry the session holds unchanged.
  Entries the gate sets itself are always sent: the hub env module's, the tier's, the test-cache `GOFLAGS`, the build-server switches and the run marker.
  The runner starts each command from a `PATH` of the provisioned Go and the distro's directories, applies the sent entries, then applies its own settings:
  `HOME`, `XDG_*`, `TMPDIR`, `GOTMPDIR`, `GOCACHE`, `GOMODCACHE`, `GOPROXY`, `GOSUMDB`, `GOTOOLCHAIN=local` and `GOTELEMETRY`.
  `GOPROXY` is a `file://` proxy over `cache/download` in the run's `GOMODCACHE`, and `GOSUMDB` is `off`.
  `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS` are removed.
  The run marker becomes the runner's own pid in its PID namespace, and `LYM_GATE_SLOT` becomes the pool's slot.
- **`gaterun.FinalEnv`** (new, `internal/gaterun/finalenv.go`).
  An `Attempt` takes a final override set that applies after the tier env and the test-cache-off `GOFLAGS` rewrite,
  to every command's environment and to `BuildEnv` when it is set.
  It holds entries to set, names to unset, and flags appended to `GOFLAGS`;
  the runner appends `-mod=readonly`.
- **Logs.**
  `Attempt.TierOnlyLogs` makes the spawn lines of the commands and of the prebuild's `go build` name the tier alone, with no directory, path or command.
  The farm runner turns it on.
  Once its RAM root is kept, the server logs to a file there (mode 0600) instead of its standard error, and its runners write their standard error to the same file.
  Lines logged before the root is ready go to the server's standard error, as do all lines of a server that keeps no root.
- **`PATTERN-gate-farm`** is added, with its check.
  `TestFarmRunRoute` in `internal/farmwire` holds the route, and the clause that the runner's default mount steps mask `/run`.
  `TestRunnerMode` and `TestRunnerNamespacesAndMounts` in `internal/farmserve` hold the vsock refusal, the environment and the loopback-only namespace.
  Dialling out and which of the caller's files travel are held by review alone.

## Design decisions

- `FinalEnv` applies last, so a sent entry or a tier env entry for any setting the runner owns is overridden and cannot redirect a cache or a proxy.
- `prlimit64` is told apart by its arguments: a read passes, a set with no old-limit pointer is skipped with return 0, and a set that also reads fails.
  This keeps `ulimit -c 0` from failing a command while the limit stays at 1.
- In the test-only non-root mode, a hard core limit already below 1 is kept as both limits instead of failing, since an unprivileged process may not raise it.
  Root never meets that case.
- `LimitCoreDumps` runs in `cmd/lymfarm` before the server starts, so the limit is inherited by everything the server starts.

## Check by hand

- On a farm machine (WSL2), run a tier and confirm `Seccomp` in a run command's `/proc/self/status` is 2, and that a `socket(AF_VSOCK, ...)` fails there.
  The tests run on Linux with a user namespace; no WSL2 machine drove them.
- On such a machine, confirm a crashing process writes no core file, and no piped dump reaches Windows.

## Merge danger

**Door:** two-way
**Blast radius:** gate
