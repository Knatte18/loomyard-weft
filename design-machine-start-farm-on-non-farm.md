# Machine start runs the farm server and its swap probe on a machine that serves no farm

`machine-start-farm-on-non-farm` · Task · bug, farm · running · Code-Burler-Review

## Seen

On 2026-12-20, after a reboot, `lym machine start` on Neve reported `failed` because its `farm_server` start failed a probe:
`/proc/swaps lists the swap /swapfile; way forward: run sudo swapoff -a and remove what turns each swap on at boot`.
Neve serves no farm: it only uses septim as its farm, and the operator rules that Neve is never a farm for another machine.
Its 34 GB swap file is the machine's own setup and stays.

## Wanted

- `lym machine start` starts no farm server on a machine that serves no peer, and so runs no swap probe there.
- A machine start whose only failure is a part the machine does not use reports success.
