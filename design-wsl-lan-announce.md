# Find a Windows farm machine by name on the local network

`wsl-lan-announce` · Task · enhancement, farm · draft

Depends on: [`peer-join-once`](design-peer-join-once.md), [`rewrite-part-1`](design-rewrite-part-1.md)

## Operator decision (2026-12-24)

This task stays a draft until the operator says when it starts.
No offer or empty queue releases it.

## What is missing

A joined machine announces its name by multicast on the local network, and `lym peer join <machine>` then links it by name.
A Windows machine that runs lym in WSL under NAT networking does neither: the announcement stays on the virtual network inside Windows,
and it hears no other machine.
`docs/gate-farm.md` tells the operator to use `--ssh` with an address there.

The operator expects such a machine to be found by name as any other, with no address to look up (2026-12-24).
The case: a laptop outside the tailnet, on one local network with the farm machine, and no relay beside them.

## Wanted

- On the laptop, `lym peer join <user>@<machine>` links to the Windows machine by name, as it does to a Linux machine.
- After that one join the two find each other by themselves on any shared network, also at a new address.
- `lym peer list` on the Windows machine shows the machines heard on its local network.

## Idea

Let the Windows side announce and listen for WSL.
The Windows setup script already registers `lym tailnet feed`, a task that hands WSL the tailnet status each minute, and points the SSH port at WSL.
The announcement must carry the port and the host key that a login through that port meets.
It must show nothing beyond what `lymnet/peerservice/multicast.go` announces today, and hearing one must still link nothing.

A change to the setup script means the operator runs it again, so carry its revision together with any other pending change to it.
