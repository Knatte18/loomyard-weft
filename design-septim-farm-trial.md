# Septim farm trial

`septim-farm-trial` · Note · research, gate

Depends on: [`farm-provisioning`](design-farm-provisioning.md)

The trial of the gate farm on Septim, which only the operator can start (D21 of the farm's design).

It measures:

- The pairing from a fresh base distro, including that `sha256sum` is present in it.
- The start probes on a Septim set up as D19 says.
- Two concurrent runs, with their peak memory beside a full RAM root.
- A night idle and a wake from sleep.
- Verdict parity with Neve on one tree.
- A listing of what changed on WSL2's disk across a run.
- Whether `/mnt/wslg` is still mounted once `guiApplications=false` is set.
- A comparison of a real `apt-get update` and install run as root, a held-lock answer included, with their recordings.
- Name resolution of the caller from inside WSL2.
- The listener lock probe on Windows.
