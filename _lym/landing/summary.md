# Run the farm's WSL start probes only in a WSL distribution

The farm server's start probes demanded WSL settings from every machine.
On a native Linux laptop, `lym peer start` in own-user mode therefore failed its farm server,
asking for a `.wslconfig` swap setting and an `/etc/wsl.conf` interop setting.

The interop and Windows drive probes now run only in a WSL distribution.
The swap probe still runs on every machine, because a run's files live in memory and a swap would page them to disk.
Only its way forward differs:
in WSL it names the `.wslconfig` setting,
and elsewhere it names `sudo swapoff -a` and the `/etc/fstab` line or systemd swap or zram unit that turns the swap on at boot.
`docs/gate-farm.md` and the `farmserve` package doc say the same.

## Design decisions

- A machine counts as WSL when the `WSLInterop` binfmt file exists or the kernel release names Microsoft.
  A server started from a systemd unit with interop off sees only the release,
  and a custom WSL kernel with interop on may show only the file.
- `WSL_DISTRO_NAME`, which `peerservice.InWSL` also reads, is not consulted by the probe.
- An unreadable kernel release counts as WSL, so the WSL probes still run, and the read error is reported as a refusal.
- `peerservice` now exports `KernelReleaseFile`, `WSLInteropFile` and `WSLKernelRelease`, so both packages share them.
- The serve mode gains `-test-kernel-release` and `-test-wsl-interop`, which replace the files the probe reads.
- The `septim-osrelease` test fixture was rebuilt by hand from a kernel version recorded earlier, not captured
  from the machine, and its `sources.yaml` entry says so.

## To check by hand

- Run `lym peer start` in own-user mode on a native Linux machine:
  with swap on, the farm server should refuse for the swap alone with the Linux way forward,
  and with swap off it should not refuse for any WSL setting.

## Merge danger

**Door:** two-way
**Blast radius:** farm
