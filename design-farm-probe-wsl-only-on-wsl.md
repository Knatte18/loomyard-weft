# Farm start probe asks a native Linux machine for WSL settings

`farm-probe-wsl-only-on-wsl` · Task · bug, farm · running · Code-Burler-Review

## Finding

On Neve, a native Kubuntu laptop, `lym peer start` in own-user mode wrote and enabled both units and started the peer service.
The own-user farm server then failed its start probe with two WSL-only demands:

- `/proc/swaps lists the swap /swapfile; way forward: set swap=0 under [wsl2] in the Windows user's .wslconfig ...`
- `/etc/wsl.conf lacks [interop] enabled=false, so Windows interop stays on; way forward: add enabled=false under [interop] ...`

`farmserve.ProbeMachine` in `lymnet/farmserve/probe.go` joins `probeSwaps`, `probeInterop` and `probeWindowsDrives` unconditionally,
while `internal/peercli/start.go` already knows whether it runs in WSL through `wslDistro`.

## Change

- Run the interop and Windows-drive probes only in a WSL distribution; a machine with no WSL settings file passes them.
- On native Linux the swap probe either names a Linux way forward (`swapoff` and the fstab line) or is dropped,
  decided from why the probe exists: a run's files live in memory and must not reach a swap file.
  Record the choice as a decision.
- Prove it with rows in the probe's existing table test: a native Linux machine with swap and no `/etc/wsl.conf`.
