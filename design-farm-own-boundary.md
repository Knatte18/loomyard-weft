# Give the farm its own module, and join a peer by starting it

`farm-own-boundary` · Task · feature, farm · draft

Depends on: [`peer-placement-keep-off`](design-peer-placement-keep-off.md), [`peer-watch-release-docs`](design-peer-watch-release-docs.md)

## Aim

Two parts designed together, the second built on the first:

1. Give the farm's code, peers, keys, SSH entry, transport, listener, server and sandbox, a module of its own,
   testable without the rest of lym.
2. Make joining a farm peer like an old BitTorrent client:
   you start it on a machine, and it is in the swarm and working, with no further steps.

## Seen

The farm's code is spread over several packages that reach into the rest of lym.
Testing it means building and running the whole tool,
while its contract with the rest of lym is narrow: a job goes in, as code, a command and a toolchain, and a result comes out.

Setting septim up as a farm peer for neve on 2026-12-16 took many hand steps over two machines:

- Building `lym` on the farm machine from a clone, then pinning the hub machine's release key by hand.
- Moving offer tokens between the machines by copy and paste, one each way.
- `lym peer approve` refuses inside a lym session, so the operator needed a separate terminal outside the hub.
- Running the peer setup script as root, and the Windows setup script as administrator.
- A stale hand-copied `lymfarm-setup.cmd` on the farm machine, from before the peer change, that still wrote the old SSH setup.
- A leftover `gate.farm.slots` machine override on the hub's machine that capped the farm below the approved slots.
- Starting the farm by hand after the farm machine restarted.

## Part 1: the farm's own module

Gather the farm, peer and transport code into one package tree that imports nothing else of lym
but a small job interface the gate side implements.
Make the tree a Go module of its own, with its own `go.mod`, in this repository,
so it cannot import lym's `internal/` packages and the compiler holds the boundary.
Give it its own fast test suite, built on `internal/testkit/farmkit` and a real sshd in a container,
that runs with no hub, run, board or tmux.

Keep it in this repository for now.
Split it into a repository of its own only once the boundary has held and something besides lym needs it:
the farm server is the `lym` binary itself, with its signed releases, self-update and toolchains,
so a split earlier would mean versioning two repositories in step.

This part adds no behaviour.

## Part 2: start and go

A farm machine needs one start step, and from then on:

- it finds the hub machines it may serve and offers itself, with one approval by the operator;
- it keeps its own setup current after a `lym` change, with no script copied between machines;
- it comes back by itself after a reboot;
- it serves the slots the operator approved, with no second count elsewhere to keep in step.

The root and administrator steps stay the operator's, but at most once per machine.
A new peer then needs no root step: root sets sshd's `AuthorizedKeysCommand` once,
and sshd asks lym's peer policy for the keys at each login,
in place of a peer setup script that rewrites `authorized_keys` after every approval.

### Joining through the orchs

The operator asks the orch for a machine to join, such as OSL46.
The orchs on both machines do the groundwork over creel: they check what the machine lacks, make the offers,
pass each other what the pairing needs, and start the farm.
The one step they never take is the approval itself, which `lym peer approve` refuses under a lym strand:
a forged or injected message must never be enough to bring a machine in.
The operator gets one pairing code, shown on both machines, and confirms it with one yes in a plain terminal on each.

### Trust stays explicit

Joining is automatic, trusting is never.
A farm runs other machines' code, and a hub's code must reach only machines the operator chose for it.
Discovery leaves a machine waiting for approval; only the operator's approval makes it a peer, per hub.
The approval shows which hubs and so which code it opens, so an easy yes cannot hide what it covers.
The peer model stays as it is: a key per peer, a forced command, runs in their own namespaces,
and approval on both sides per hub.

A link sends no code by itself.
A hub's code goes to a peer only when that hub turns the farm on and names the peer,
and the peer is approved for that hub's origin.
Linking a machine whose hubs leave the farm off moves none of their code.

### Network

Machines on one tailnet find and reach each other with no further step.
A machine that cannot join one, such as a managed work laptop, needs one of:

- the outbound SSH transport, `gate.farm.transport: ssh`, to a farm it can reach, such as through a forwarded router port;
- a rendezvous server both sides dial, which is more to run and more to attack;
- one fixed farm for that machine, with no swarm.

Which way a machine takes is the operator's choice, never lym's.
