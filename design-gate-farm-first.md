# Send tier1 and above to the farm whenever it has a free slot

`gate-farm-first` · Task · enhancement, gate, farm

## What the operator decided

Under `beam.gate_host: auto`, a tier run of tier1 or above goes to the farm whenever the farm has a free slot for it.
This machine's pool is the reserve: a run waits here only while the farm has no free slot, or the farm is no candidate.
Tier0 and a tier whose `farm` is false keep their current placement.
The farm runs the hub's gates about three times as fast as this machine on a full tier,
and keeping tier1 off this machine leaves its slots to tier0.

## What happens now

`gateslot.ChooseMachine` in `internal/gateslot/chooser.go` sends a run to the machine with the earlier expected finish,
from the median run times of the latest runs per host, tier and gate key, plus each queue's expected wait.
On 2026-12-11, after the hub went to `gate_host: auto`, tier1 calls split evenly between the two machines.
Every tier1 run kept on this machine by the weighing had a free farm slot.
A small targeted tier1 run measured 13 to 16 s here against 18 s on the farm,
since the farm's run time includes sending the worktree, so the weighing kept it here.

## The change

- When the farm is a candidate and its queue report shows as many free slots as the run asks for, with no request queued ahead of it,
  place the run on the farm without weighing finishes, for tier1 and every tier above it.
- When the farm has no such free slot, weigh as today, so a run never waits on a full farm while this machine is free.
- A run that already waits locally moves to the farm as soon as a farm slot frees, within the waiting loop's current re-weighing.
- Record the reason in the placement record, so `lym gate report` and a run record show that farm-first decided.
- Pinned runs, the bars in `farmBar` and tier0 are unchanged.

## Tests

One test of `ChooseMachine` with a free farm slot and faster local medians, expecting the farm for tier1;
one with a full farm, expecting today's weighing.
