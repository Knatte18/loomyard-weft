# The expected-finish chooser between the caller's slots and the farm's

`farm-chooser` · Task · feature, gate · draft

Decision record: [Sketch](decision-farm-chooser.md)

Depends on: [`farm-tier-run`](design-farm-tier-run.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-tier-run's farm lease, queue report, RunRecord.Host and no-verdict outcome. D15 whole: the pure chooser in internal/gateslot; the expected run time as the median WallSec of the last 20 verdict records on that host for the tier and gate key, with its fallbacks; the local queue simulated from free slots, holders' starts and the priority tickets; every waiter, PriorityOther included, holding a ticket that gains its tier and gate key; a rank-0 ticket outranking nobody; only tickets a live waiter holds counted, and an unheld ticket of any rank removed past the stale-ticket age; Holder gaining the gate key; the farm's figure from its queue report with trim and update holds; the estimate before acquiring and once a second while waiting; the farm on a tie; the 10 % move margin with the left request cancelled; a started run never moving; and the detached front's wait cap counting a call toward a host only when every verdict tier ran there, taking the longer host median.
Delivers: Each tier run queues where it is expected to finish first and moves when the other machine gets 10 % ahead.
Exports: the chooser function in internal/gateslot.

The part changes these packages:

- internal/gateslot (about 700 changed lines)
- internal/gatecli (about 450 changed lines)
