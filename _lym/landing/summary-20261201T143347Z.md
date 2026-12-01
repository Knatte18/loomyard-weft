# Farm server start probes and `lymfarm --probe`

A farm machine that is set up wrongly can reach Windows without the network, or hang every closed-port connect.
The server now probes for that before it starts and refuses, naming each cause and the way past it.
A new `lymfarm --probe` runs the same probes plus a self-check of the binary, for a start script to call first.

## What changes

`internal/farmserve` gains `ProbeMachine`, run by `lymfarm serve` before it takes its lock.
It runs every probe and joins the failures under `ErrMachineProbe`, one line per cause with its way forward:

- a connect to a closed loopback port must be refused within one second, since WSL's mirrored networking hangs it;
- `/proc/swaps` must list no swap;
- `/etc/wsl.conf` must hold `[interop] enabled=false`; the probe reads the setting, never the `WSLInterop` binfmt entry;
- `/proc/mounts` must hold no `drvfs` or `9p` mount whose source is a drive letter and a colon;
- a process of the server's own binary, started as each runner is, must make the runner's namespaces, take its mount steps, set its core file size and install its seccomp filter.
  It runs as `lymfarm run -probe`, the runner mode ended once the filter is in.

A failed seccomp install now names `wsl --update` as the way forward, since WSL2's kernel ships with WSL.
The message comes from the filter step itself, so a runner that fails it later names it too.

The probes read their files and the closed port through one `Probes` set in the server's options.
`DefaultProbes` holds the real paths.
The exported readers `ReadSwaps`, `ReadMounts` and `ReadWSLConf` parse those files.
The mount-table parser the runner's mount steps already used now also keeps each mount's source, and is the one parser for both.

`SelfCheck` runs the handshake between a farm end and a caller end over an in-memory pipe with a fixed test token, then sends one frame each way.

In `cmd/lymfarm`:

- `lymfarm --probe` runs `SelfCheck` and then `ProbeMachine`, and prints the handshake version alone on a line when both pass.
  It exits 5 when the binary fails its self-check and 4 when the machine fails a probe.
- `lymfarm serve` exits 4 on a failed probe and holds its window open, as it already does for a held lock.
- The test-only flags `-test-swaps`, `-test-mounts`, `-test-wsl-conf`, `-test-closed-port` and `-test-refuse-within` replace the probes' inputs.

The farm start script now passes its own arguments to `lymfarm serve`, so a test can run the script in the test mode.

## Recordings and tests

`internal/farmserve/testdata/probes` holds the recorded files, with `sources.yaml` naming each one's command, machine, date and kernel:

- Neve's `/proc/swaps` and `/proc/mounts`;
- Septim's `9p` mount line and its `/etc/wsl.conf`.

A swap table with no swap is Neve's cut to its header line.
`farmkit.Probes` hands tests these paths.
`farmkit.ProbeFlags` points a server at a machine that passes, and every farm server a test starts now gets those flags.

- `TestProbeReaders` (offline) runs each reader over every recording.
- `TestProbeReadersMatchThisHostsTables` holds the readers to this host's real swap and mount tables: the header line, and the fields they read.
- `TestStartProbes` runs the built binary in an unprivileged user namespace.
  Septim's setup passes `--probe`, which prints version 1.
  A listed swap, a missing WSL settings file and a closed-port connect that hangs each make both `--probe` and `serve` exit 4, naming the cause.
  The hanging connect comes from a listener whose accept queue a held connection fills.

## Design decisions

- The probes run in `lymfarm serve` before `farmserve.Run`, not inside it.
  `Run`'s in-memory tests then start no process.
  A second server still reports the held lock with exit 3, once its own probes pass.
- Tests that started `lymfarm serve` outside the test mode now pass `-test-root`.
  The namespace probe needs the capabilities the test mode hands its runners, which a server started outside that mode as a non-root user loses at exec.
- When no address is given, the closed-port probe binds a loopback port and closes it, then connects to it.
  Its one-second bound can be replaced in tests, so no test waits it out.
- A server that refuses to start never connects, so `lym gate status` reports the farm as down with its existing "no farm is connected" reason.
  The cause shows in the farm's own window, which stays open.
  Carrying the cause to the caller would need a protocol change, which this change does not make.
- The drive-mount refusal has no test: Septim keeps automount off, so no mount line with a Windows drive was recorded.
- Septim's `wsl.conf` recording is written one key per line under its sections, as the operator reported the file.

## Merge danger

**Door:** two-way
**Blast radius:** farm
