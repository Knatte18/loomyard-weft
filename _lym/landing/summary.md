# Run the farm's WSL start probes only in a WSL distribution

On a native Linux machine the own-user farm server failed its start probes with two demands that only apply to WSL:
turn off Windows interop in `/etc/wsl.conf`, and turn off swap in the Windows user's `.wslconfig`.
`farmserve.ProbeMachine` ran the interop, Windows-drive and swap probes on every machine without checking whether it was in WSL.

## What changes

- `ProbeMachine` reads the kernel's release (`Probes.KernelRelease`, by default `/proc/sys/kernel/osrelease`).
  It runs the interop and Windows-drive probes only when that release names a WSL kernel.
  A machine whose release does not name WSL passes both, with or without an `/etc/wsl.conf`.
  An unreadable release file is reported as a failure and counts as WSL, so the WSL probes still run.
- The swap probe still runs on every machine.
  Off WSL its way forward is `sudo swapoff -a` plus removing each swap's line from `/etc/fstab`.
  In WSL it stays `swap=0` under `[wsl2]` in `.wslconfig`.
- `peerservice` exports `KernelReleaseFile` and `WSLKernelRelease`, so the probe and `InWSL` share one test for a WSL kernel.
- The serve and probe modes take `-test-kernel-release <path>` beside the other probe file flags.
  `farmkit.ProbeFlags` points it at a WSL2 kernel release, so test servers still probe as a WSL farm machine.

## Design decisions

- **Swap stays refused on native Linux, with a Linux way forward.**
  The swap probe is there because a run's files live in memory, in the RAM root, and a swap would page them to disk.
  That risk is the same on native Linux, so the probe stays and only its way forward changes.
  A machine like Neve still has to turn swap off before it can serve.
- **WSL is detected from the kernel release alone, not from `peerservice.InWSL`.**
  The farm server starts from a systemd unit in a distribution with interop off.
  There, neither `WSL_DISTRO_NAME` nor the WSLInterop file is present, so the kernel release is the only reliable signal.
  Because the signal is a file, tests can point it at recordings, the same way they do for the other probe files.
- **Recordings.** `neve-osrelease` was recorded on Neve.
  `septim-osrelease` was not recorded: it is rebuilt from the kernel release that the other Septim recordings' version lines name, and `sources.yaml` marks it that way.

## Tests

`TestProbeMachine`, which replaces the root-only table, adds rows for:

- a native Linux machine with swap and no `/etc/wsl.conf`: refused for its swap alone, with the `swapoff` way forward and no interop or drive line;
- a WSL distribution with the same swap and no settings file: refused for swap through `.wslconfig` and for interop.

`TestProbeReaders` reads both kernel-release recordings.

## To check by hand

On Neve, after `sudo swapoff -a`, start the own-user farm server again (`lym peer start`).
The start probes should pass without any WSL demand.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
