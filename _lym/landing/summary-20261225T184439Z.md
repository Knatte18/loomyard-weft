# Find a Windows farm machine by name on the local network

A machine that runs lym in WSL under NAT networking neither announced itself on the local network nor heard others there.
A join with it needed `--ssh` and an address.
Its Windows host now announces and listens for it:

- `lym peer join <user>@<machine>` on another machine links with a WSL farm by name, as with a Linux machine.
- After that one join the two find each other again on any shared network, also at a new address.
- `lym peer list` on the WSL machine shows the machines heard on its local network.

The Windows host needs no `tailscale` for this.
Nothing new starts WSL or the farm: on a farm it works while the farm window is open,
and on a machine that only sends, while the distribution runs.

A WSL machine set up earlier needs its Windows script run again: the script's revision rises from 6 to 7.
Running it once also brings what revision 6 added.

## Design

- Once a minute the host scripts `farm.ps1` and `feed.ps1` call the new mode `lym farm local-network`.
  It takes the packets the host heard and answers with the packet to announce.
  The peer service in WSL uses `HostNetwork` in place of `Multicast`, so what an announcement does stays in one place.
- The packet is the one every machine announces, and hearing one still links nothing.
- The host says which of its ports leads to WSL's SSH server, and gets a packet only when the packet names that port.
- A WSL machine that only sends is not announced, since no SSH port of its host leads to WSL.
  It hears others and can join them by name, and `lym peer list` there says so.
- An own-user WSL machine gets no Windows script, so it still needs `--ssh`.
- The task `lym tailnet feed` now runs for up to ten rounds a minute apart instead of one round per start.
  Its socket stays open between rounds, so announcements that arrive in between are not lost.
  Its time limit rises from 1 to 15 minutes, so a run that hangs blocks the feed for longer than before.
- The host script adds the firewall rule `lym local network`, which lets UDP port 42100 in from the local subnet.

No new test function was added.
`TestMachinesOnALocalNetworkFindEachOtherAndLinkByOneJoin` now moves a linked machine behind a Windows host,
and the tests of the Windows scripts check the new calls.

## To check by hand

No automated test runs the PowerShell, its sockets or its firewall rule.
After running the new Windows script on a farm:

- Turn the farm on, wait some minutes, and see that `lym peer list` on a laptop on the same network shows the farm.
- Run `lym peer join <user>@<machine>` on the laptop, and see that the two link.
- See that `lym peer list` on the farm shows a machine there that is not linked.
- Move both to another network, and see that they link again with no new join.
- On a WSL machine that only sends, see that `lym peer list` shows the machines of the network,
  and that a stopped distribution stays stopped.

Errors of the host scripts go to `%ProgramData%\lymfarm\farm.log`.

## Merge danger

**Door:** two-way
**Blast radius:** farm
