# Record the second tenter trial on the sandbox hub, red at daily use

Adds `docs/research/area-trial-lyt-steps-4-7.md`, the report of steps 4 to 7 of the tenter trial plan,
run on the sandbox hub `lyt` with `shuttle.tenting` on.
The first trial's report and the research index now point to it. No code changes.

Results:

- **Closed means closed: green.** A confined agent was refused every read and write tried outside its grants.
- **Daily use: red.** Pause and resume held, but with tenting on the orch cannot be started again after a hub restart,
  since a start under tenter in the prime is refused.
  A landing with its deploy was not shown under tenting.
- **Creel: green.** The agent reached its own hub's orch, and its post to another hub's orch came back refused.
- **Cost: not run**, because the trial stops at the first red step.

The report also records faults met on the way: a 30 s tenter start check killed under load,
a lock-order deadlock between the account ledger and the account file,
and creel counting an unconfined orch as tented.

Design choices:

- The trial's four filed tasks stay within its cap of six.
- A tented start that failed before its agent ran is recorded as a fault and not as a step's result.
- `shuttle.tenting` was turned off once, after the red step, to bring the sandbox hub back, and is on again.

## Merge danger

**Door:** two-way
**Blast radius:** docs
