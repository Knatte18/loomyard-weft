# Landing queue: a run reaching Finalize seconds after the lock holder starts gating never joins its batch

`landing-batch-late-arrival` · Task · enhancement, landing · running · Code-Burler-Review

Imported from [issue #404](https://github.com/Knatte18/loomyard/issues/404).

## Seen

Two small root runs reached Finalize on `main` within seconds of each other.
The first took the parent lock and started its finalize gate (tier0 and tier1 whole, about 12.5 minutes).
The second logged `landingshed: another run holds the parent lock, so the run gates its merge with the parent before it waits`,
and ran its own finalize gate against the old parent tip, in parallel on the second gate slot.
When the first run landed, the parent had moved, so the second run took the lock and ran the finalize gate again on the new tip.

The two runs never formed one landing batch, though they arrived at Finalize seconds apart.
The second run's first gate was wasted, and its Finalize took two full gates in a row instead of one shared gate.

## Expected

Runs that reach Finalize on the same parent close together in time land as one batch through one gate.
A run that arrives while the holder's gate has only just started joins the batch,
for example by restarting the batch gate while it is young, or by waiting a short collection window before the gate starts.
At the least, a run that pre-gates while it waits gates its merge onto the holder's head rather than the old parent tip,
so it can land without a second gate when the holder lands as gated.

## Workaround

None; the late run pays a second full finalize gate.