# Join a farm peer by starting it, like a torrent client

`farm-peer-start-and-go` · Note · feature, farm

Depends on: [`farm-own-boundary`](design-farm-own-boundary.md)

## Seen

Setting septim up as a farm peer for neve on 2026-12-16 took many hand steps over two machines:

- Building `lym` on the farm machine from a clone, then pinning the hub machine's release key by hand.
- Moving offer tokens between the machines by copy and paste, one each way.
- `lym peer approve` refuses inside a lym session, so the operator needed a separate terminal outside the hub.
- Running the peer setup script as root, and the Windows setup script as administrator.
- A stale hand-copied `lymfarm-setup.cmd` on the farm machine, from before the peer change, that still wrote the old SSH setup.
- A leftover `gate.farm.slots` machine override on the hub's machine that capped the farm below the approved slots.
- Starting the farm by hand after the farm machine restarted.

## Idea

Operator's picture: like an old BitTorrent client.
You start it on a machine, and it is in the swarm and working, with no further steps.

A farm machine would then need one start step, and from then on:

- it finds the hub machines it may serve and offers itself, with one approval by the operator on the hub's side;
- it keeps its own setup current after a `lym` change, with no script copied between machines;
- it comes back by itself after a reboot;
- it serves the slots the operator approved, with no second count elsewhere to keep in step.

The root and administrator steps stay the operator's, but at most once per machine.
