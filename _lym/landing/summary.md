# farmserve: start probes and `lymfarm --probe`

The farm server now refuses to start on a machine set up wrongly, and says why.
`lymfarm --probe` lets a caller tell a bad machine from a bad binary.

## What changes

`internal/farmserve/probe.go` adds the start probes, run by `ProbeMachine` before the server reads its pairing:

- A connect to a closed loopback port must be refused within 1 s.
  A timeout is reported as the mirrored-networking hang, with `networkingMode=nat` as the way forward.
- `/proc/swaps` must list no swap.
- `/etc/wsl.conf` must hold `[interop] enabled=false`; a missing file fails the probe.
  The probe reads the setting, never the binfmt entry `WSLInterop`, which may stay registered for the whole VM.
- `/proc/mounts` must hold no `drvfs` or `9p` mount whose source is a drive letter and a colon.
  A `9p` mount such as WSL's `drivers` has no drive letter and passes.
- A process of the runner binary, started in the same namespaces and with the same mount steps as a run's runner,
  must make them, take its mount steps, set its core file size and install its seccomp filter.
  A failure here names `wsl --update` as the way forward, since WSL2's kernel ships with WSL.

Every probe reads its files and its closed-port address through one `Probes` value.
`DefaultProbes` holds the production paths, and `lymfarm serve` takes `-test-swaps`, `-test-mounts`, `-test-wsl-conf`,
`-test-closed-port` and `-test-refuse-within` to replace them in tests.
Each failed probe adds one line naming the cause and the way forward, and `ProbeMachine` returns them joined under `ErrMachineProbe`.

`cmd/lymfarm`:

- `lymfarm serve` exits 4 when a start probe fails, and holds its window open as it does for exit 3.
- `lymfarm --probe` runs the handshake's self-check over a fixed test token, then every start probe.
  It prints the handshake version alone on a line when both pass.
  It exits 5 when the binary fails its self-check, and 4 when the machine fails a probe.
  `-test-self-check-mismatch` hands the self-check a different caller token, so a test can reach exit 5.
- The runner mode takes `-probe` in place of a run directory and ends once its seccomp filter is installed.
  `launch.startInNamespaces` now carries the nested-user-namespace fallback that `startRunner` held,
  so the probe and a run start their namespaces the same way.

`renderStartScript` in `internal/gatecli/pair.go` hands the script's arguments to `serve`, so a test can pass the `-test-` flags through the start script.

`farmlisten.State.DownReason` extends the no-farm reason: when the farm's window names a failed start probe,
fix the cause it names, and `lymfarm --probe` on the farm lists every cause.

`ReadSwaps`, `ReadMounts` and `ReadWSLConf` are exported so tests outside `internal/farmserve` can run them over every recording.
Recordings of Neve's `/proc/swaps` and `/proc/mounts` and Septim's `9p` mount line and `wsl.conf` are in `internal/farmserve/testdata/probes`,
each with its source, date and version in `sources.yaml`.
No drive-letter `drvfs` line is recorded, because Septim keeps automount off.

`TestStartProbes` in `probe_integration_linux_test.go` starts the server and shows that it refuses to start, naming the cause, in three cases:
a closed-port connect that hangs past 1 s through an injected address, a listed swap, and a missing `wsl.conf`.
It also shows that Septim's `9p` `drivers` mount, which has no drive letter, a swap list with no swap and Septim's `wsl.conf` pass.
Every probe content in it is a recording.
`TestProbeSelfCheckThatFailsExitsFive` drives exit 5, and `TestProbeReadersMatchThisHostsTables` checks the readers against this host's real tables.

## Design decisions

- Interop is checked by the `wsl.conf` setting alone.
  Whether `enabled=false` removes the `WSLInterop` binfmt entry is unsettled, so the probe rests on neither reading.
  A run stays protected from interop by the runner's masked `/run`, its environment without `WSL_INTEROP` and its seccomp filter, which refuses `AF_VSOCK`.
- The namespace probe runs the runner binary itself, so a machine that cannot start a runner fails at start, not on the first run.
- Exit 4 and exit 5 are kept apart so the start script and the self-update can tell a machine to fix from a binary to replace.

## To check by hand

- `lym gate status` shows a down farm's reason through `State.DownReason`.
  The probe's cause line reaches only the farm's own window, and the down reason points there instead of carrying the cause.
  Check that this is enough for a caller whose farm refused to start.
- Exit 5 of `lymfarm --probe` is driven through `-test-self-check-mismatch`.
  Check that the test reaches it on the built binary, and that a real protocol break would too.
- The drive-letter refusal is untested against a recording, since Septim holds no such mount.
  Check `isWindowsDrive` and `probeWindowsDrives` by reading.
- The namespace probe's private remount is untested in the non-root mode, where a mount namespace inside a user namespace turns shared mounts slave.

## Merge danger

Every `lymfarm serve` start now runs `ProbeMachine`, so a server on a wrongly set-up machine refuses to start.
The change also reaches `cmd/lymfarm`, `farmlisten`, `gatecli` and `internal/testkit/farmkit`.

**Door:** two-way
**Blast radius:** lymfarm
