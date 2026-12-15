# Let approved lym machines trade work, the gate farm among it

`lym-peer-mesh` · Task · feature, farm, creel · running · Discussion-Bouncer

Decision record: [Sketch](decision-lym-peer-mesh.md)

## Seen

A gate farm today is `lym farm serve` (ea21839df), a server that a hub's machine pairs with once over SSH (`docs/gate-farm.md`):
the hub installs and starts it on the farm machine, and the farm dials back to the hub's listener.
A machine that takes no inbound connection sets `gate.farm.transport: ssh`,
and its own SSH session's reverse forward carries the farm's dial, so only outbound SSH leaves it.
Creel already carries mail between machines (`<machine>::<hub>:<role>`),
but only a paired farm takes work from another machine.

## Idea

The same `lym` binary runs on each of the operator's machines, OSL46, Septim and Neve,
and each can reach the others over SSH, so they run gates for each other (operator, 2026-12-14):

- `lym` is the one binary, and it does everything: a machine that is only a farm, such as Septim, runs `lym` too.
  The first step is built: `lymfarm` is folded into `lym` (ea21839df).
- Every machine that runs `lym` and actively joins the cluster offers its hardware to the others.
  A machine can opt out of serving.
- Any machine can run another machine's gates; Septim takes gates first.
- A machine can keep every gate off itself.
- A machine that is only a farm keeps a window open that shows which machine and hub runs which gate on it, and how far each has come.
- Every machine can be a farm for the others, a hub's machine too:
  Neve can run OSL46's gates, and OSL46 Neve's.
- Every linked machine runs the same `lym` version, deployed from Neve over the links.
  The signed release and a receiver's verified install are built (2a08bab77),
  and so is the farm's side (13b212e45): a farm pins one release key and swaps its server only to a newer verified release.
- Two machines work together only after each has approved the other, and each states what it accepts from a peer:
  which hubs, and what limits on load.

The hub view's gate-runs panel (a8402fdcd) leaves out the tier runs other machines send to this machine;
those rows wait for this work (hub view decision record, Out, 2026-12-14).

## Decided (operator, 2026-12-15)

- **Links:** as the farm does now.
  The machine that sends work dials the machine that runs it;
  a machine that takes no inbound connection reaches its peers through its own outbound SSH session's reverse forward,
  as `gate.farm.transport: ssh` does.
  Each machine holds its own key per peer.
- **What a peer runs:** gate tiers only, tests and builds.
  No runs, no agents and no remote control of another machine's sessions.
- **Which code leaves a machine:** remote gate runs are off by default for every hub.
  The operator turns them on per hub, naming the peers allowed, and carries the responsibility for that choice;
  lym never turns one on by itself.
- **Slack:** for sporadic messages and first contact between machines only, as it is slow.
  SSH carries everything that runs over time: offers, approvals, results and data.
- **The peer link builds on the farm's SSH pairing:** the pairing becomes a mutual approval,
  and a peer's gate runs under a farm user of its own on the serving machine, as in Septim's distribution now,
  so a peer's test never reaches the serving user's keys, logins or repositories.
- **OSL46:** OSL46 is fast for most work; only Go is very slow there,
  as Cortex XDR holds each new binary about 10 s and scans every file opened, and an exception may come.
  So OSL46 can serve peers, but no other user can be added there, only the operator's own, which is already restricted.
  Once its Go gates can run on Septim or Neve, LoomYard development on OSL46 can open up;
  that change of the standing rule is a later decision, outside this entry.

## Open questions

- What keeps a peer's gate run off the serving user on a machine where no farm user can be added, such as OSL46:
  a tent under the operator's user is the likely answer.
- How a hub routes by language, so that its Go gates leave a machine where Go is slow while its other gates stay.
