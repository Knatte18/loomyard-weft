# Peer to peer gate runs with one opt-in per machine, over Tailscale or SSH on the LAN

`peer-one-opt-in` · Note · sketch, farm, gate

Decision record: [Sketch](decision-peer-one-opt-in.md)

## Wanted (operator, 2026-12-22)

- lym started on machines A and B can exchange gate runs, but only where the operator opted in.
- A machine C joined to the same Tailscale network finds A and B at once when the operator opted it in.
- A machine that cannot join Tailscale takes part over SSH on the LAN. This must be supported.
- Machines differ in role:
  - Septim develops no code and only runs gates for others.
  - OSL46 can in theory be both a sender and a runner. It cannot join Tailscale, and is reached over SSH on the LAN.
  - Neve sends, and is never a farm for OSL46.

## Seen in today's code

- The peer service finds the operator's own tailnet machines within a minute, but finding one grants nothing.
- Each pair needs an approval at a terminal on both machines, so C with A and B takes four.
- Each hub names the machines it may send to in `gate.farm.peers`.
- A machine without a farm user runs others' gates only after `lym peer serve on --own-user`,
  and its start check refuses a machine with swap, as an ordinary laptop has.
- Without Tailscale, the operator carries offer tokens between the machines by hand,
  sets the SSH transport per machine, and approves each pair.
- Two WSL distributions never find each other.
- The only live trial covered Neve sending to Septim: `docs/research/peer-machines-live-trial.md`.

## Idea

- One opt-in command per machine. Without it nothing is found, sent or served.
- The opt-in records the machine's role: sends, runs for others, or both, and for whom it runs.
- Over Tailscale, opted-in machines of the same tailnet user find each other with no further naming.
- Over SSH, the opt-in names one reachable machine by its SSH destination, and the link is set up in that one step.
  It works whichever of the two machines can log in to the other.
- After the opt-in, both kinds of link behave alike: same roles, placement, releases and refusals.
- Each hub keeps its own switch for whether its code may leave the machine. When it is on, new machines need no naming in the hub.
- Swap does not shut an ordinary machine out as a runner.
- The new flow replaces the pairwise approval and the token flow, and does not stand beside them.

## Open, for the operator

- Is the opt-in on the new machine enough, or does one machine already in the group also say yes once?
  The first is the simplest; anyone who gets into the Tailscale account could then add a machine and run code on the others.

## Done when

On real machines, a third machine joins over Tailscale and one joins over SSH on the LAN, each with its one opt-in,
and gate runs go in every direction the roles allow.

## For the design run (2026-12-23)

The operator released this design to run while the farm is away.
The run designs only: it starts no gate on another machine and changes no peer, serve or farm setting on any machine.
What must be proved on real machines goes into the record as a live trial for later.

The open question above stays the operator's.
Design for the opt-in on the new machine being enough, as the hub orch recommends,
and state in the record what a single yes from a machine already in the group would add, so the operator can choose.

The operator reads the Sketch before it is split; it is not promoted before that.


## Before the raddle run

Operator decision (2026-12-23): the operator goes through this Sketch with the orch before it is promoted to its raddle run.

Operator decisions (2026-12-23), which the record does not hold yet:

- Machines find each other by themselves, and `lym peer list` shows them by their lym names. A machine shows only while its lym runs.
- A machine joins without a role, and the operator sets the role afterwards. lym holds no default or example naming the operator's own machines.
- The new machine's own opt-in is enough; no machine already in the group confirms it.
- A machine outside Tailscale is found on the local network, and the operator picks it by name once.
- A machine linked with both ends may relay between them: OSL46 cannot reach Septim, but Neve on the same LAN as OSL46 can.
- OSL46 cannot serve as a farm today, since the operator lacks the rights to set one up there. It sends only.

Still open: whether today's paired machines move by one join each, with the automatic move and the swap back of a failed release cut.
