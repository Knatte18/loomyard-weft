# Let approved lym machines trade work, the gate farm among it

`lym-peer-mesh` · Note · feature, farm, creel

## Seen

A gate farm today is `lym farm serve` (ea21839df), a server that a hub's machine pairs with once over SSH (`docs/gate-farm.md`):
the hub installs and starts it on the farm machine, and the farm dials back to the hub's listener.
A machine that takes no inbound connection sets `gate.farm.transport: ssh`,
and its own SSH session's reverse forward carries the farm's dial, so only outbound SSH leaves it.
Creel already carries mail between machines (`<machine>::<hub>:<role>`),
but only a paired farm takes work from another machine.

## Idea

The same `lym` binary runs on each of the operator's machines, OSL46, Septim and Neve,
and each can reach the others over SSH, so they trade data and run work for each other (operator, 2026-12-14):

- `lym` is the one binary, and it does everything: a machine that is only a farm, such as Septim, runs `lym` too.
  The first step is built: `lymfarm` is folded into `lym` (ea21839df).
- Every machine that runs `lym` and actively joins the cluster offers its hardware to the others.
  A machine can opt out of serving.
- Each hub sets whether its gates may run off its local machine.
  The default is that every gate runs locally.
- Any machine can run another machine's gates; Septim takes gates first.
- A machine can keep every gate off itself.
  Example: develop LoomYard on OSL46, where Cortex XDR holds each new binary about 10 s and scans every file opened,
  with every one of its gates running on Neve or Septim.
- A machine that is only a farm keeps a window open that shows which machine and hub runs which gate on it, and how far each has come.
- Every machine can be a farm for the others, a hub's machine too:
  Neve can run OSL46's gates, and OSL46 Neve's.
- Every linked machine runs the same `lym` version, deployed from Neve over the links.
  The signed release and a receiver's verified install are built (2a08bab77),
  and so is the farm's side (13b212e45): a farm pins one release key and swaps its server only to a newer verified release.
- Two machines work together only after each has approved the other, and each states what it accepts from a peer:
  which kinds of work, which hubs, and what limits on load.

The hub view's gate-runs panel (a8402fdcd) leaves out the tier runs other machines send to this machine;
those rows wait for this work (hub view decision record, Out, 2026-12-14).

Slack links the machines too, and works whether or not SSH reaches between them:
it can carry the coordination, such as offers, approvals and results, while SSH, where it reaches, carries the data.

The operator sees this as close to a cluster: it opens much, and much can go wrong in it.

## Open questions

- How the SSH links are coordinated: which machine dials which, who holds which keys,
  and what happens where one machine cannot reach another;
  the farm's SSH transport already lets a machine that takes no inbound connection reach a farm.
- Whether the peer link replaces the farm's SSH pairing or builds on it,
  and what keeps a peer's work off the host's user and root as the farm user does now.
- What a peer may run: gate tiers alone, or runs and agents too.
- How a machine that is no WSL distribution, such as Neve, keeps a peer's runs off its own user,
  as the farm user in Septim's distribution does now.
- Which code may leave a machine: code from a machine with data under other rules,
  such as OSL46's NORCE work, must never reach a peer that lacks the approval for it.
  The operator keeps that call for each pair of machines.
- Today's rule is no LoomYard development on OSL46; this would change it, and that is the operator's decision.
