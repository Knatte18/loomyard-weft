# Let approved lym machines trade work, the gate farm among it

`lym-peer-mesh` · Note · feature, farm, creel

## Seen

Each machine's lym stands alone today.
A gate farm is a separate server, `lymfarm`, that a hub's machine pairs with once over SSH (`docs/gate-farm.md`):
the hub installs and starts it on the farm machine, and the farm dials back to the hub's listener.
Creel already carries mail between machines (`<machine>::<hub>:<role>`),
but no machine can hand another machine work, such as a gate run, unless the other is a paired farm.

## Idea

Let the lym instances on the operator's machines know each other and trade work, the gate farm among it:

- Every machine's `lym` can serve as a farm itself, so a farm such as Septim's is the `lym` binary running as a server,
  ready to take work, rather than a separate `lymfarm` install.
- Two machines work together only after each has approved the other, and each machine states what it accepts from a peer:
  which kinds of work, such as gate tiers, which hubs or languages, and what limits on load.
- A machine whose own runs are slow or held back can send every gate to a faster peer.
  Example: develop LoomYard on OSL46, where Cortex XDR holds each new binary about 10 s and scans every file opened,
  and run all its gates on Neve.

## Open questions

- Whether the peer link replaces the farm's SSH pairing or builds on it, and what keeps a peer's root off the host as the farm does now.
- What a peer may run: gate tiers alone, or runs and agents too.
- Which code may leave a machine: code from a machine with data under other rules,
  such as OSL46's NORCE work, must never reach a peer that lacks the approval for it.
  The operator keeps that call for each pair of machines.
- Today's rule is no LoomYard development on OSL46; this would change it, and that is the operator's decision.
