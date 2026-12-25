# lymnet: find a WSL machine by name on the local network

A machine that runs `lym` in WSL under NAT networking is not on the local network,
so it neither announced itself nor heard others, and linking with it needed `--ssh` and an address.
Its Windows host now announces and listens for it.

- On a farm, `lym peer join <user>@<machine>` on another machine links with the Windows machine by name
  while the farm window is open, and the two find each other again at a new address.
- On a machine that joins with `--send` alone, the host hears other machines while the distribution runs.
  It is not announced, since no SSH port of the host leads to WSL; `lym peer join <machine>` there links it.
- `lym peer list` on either shows the machines the host heard.
- An own-user WSL machine gets no Windows script and still needs `--ssh`.

The Windows script rises to revision 7, so it has to be run again from Windows.
Nothing new starts WSL or the farm.

## Design

- The host scripts hand what they heard to the distribution once a minute through the new mode
  `lym farm local-network`, and send the packet it answers with.
  The peer service uses `HostNetwork` in WSL, in place of `Multicast`.
- The announced packet holds what any machine announces, at the host's address.
  It is handed out only on a joined machine, and only when it names the SSH port the host points at WSL.
  Hearing one still links nothing.
- The script adds the firewall rule `lym local network`, which lets UDP port 42100 in from the local subnet.
- The scheduled task `lym tailnet feed` now stays running for up to ten rounds a minute apart,
  so that its socket stays open between them.
  It also runs on a host with no `tailscale`.

## To check by hand

The PowerShell scripts were not run: they were checked by reading and by tests of the rendered text.

- Run the new script on a farm, then join it by name from a laptop on the same network with no tailnet or relay.
  Move one of the two to another address and see that they link again.
- `lym peer list` on the Windows machine shows the machines on its network.
- On a machine that joins with `--send` alone, the script registers the task,
  and `lym peer list` shows what the host heard.
- `Update-LocalNetwork` in `lymnet/peerengine/windowshost.go` checks that the distribution runs
  directly before its `wsl.exe -d` call, so that a stale check does not start WSL unasked.
  Stop the distribution during a round and see that it stays stopped.

## Merge danger

**Door:** one-way
**Blast radius:** lymnet

A revert does not remove the host script, the scheduled task or the firewall rule from a Windows machine
where the new script has run, and that script goes on calling `lym farm local-network`.
