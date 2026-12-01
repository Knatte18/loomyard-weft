# One desktop shortcut on Septim sets up SSH into the farm WSL

`septim-ssh-shortcut` · Note · enhancement, farm, gate

## Seen (2026-12-01)

Reaching WSL2 on Septim from Neve over SSH took the operator many hand steps across a root WSL shell and an admin PowerShell:
installing `openssh-server` on port 2222 with Neve's key for root, and a `netsh interface portproxy` from Windows to WSL's NAT address.
Mirrored networking cannot replace the port proxy, since the farm needs NAT.
Under NAT, WSL's address changes at each restart, so the port proxy goes stale after a reboot.
WSL also shuts its VM down soon after its last process ends:
on 2026-12-01 one SSH call ran right after the shortcut, and every later connection was reset, with the port proxy pointing at nothing.

## Idea

The farm's Septim setup puts one desktop shortcut on Windows that does all of it, elevating itself:
it installs and starts sshd in the farm distro, adds the hub machine's key,
and points the port proxy and the firewall rule at WSL's current address.
Clicking it again after a reboot refreshes the port proxy, or a logon task does so on its own.
It keeps the VM up, such as through `vmIdleTimeout=-1` in `.wslconfig` or a kept-alive process in the distro, so sshd stays reachable.
