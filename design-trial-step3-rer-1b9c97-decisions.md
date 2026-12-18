# Rerun tenter trial step 3 once the write probe is fixed

`trial-step3-rer-1b9c97-decisions` · Note · feature

Depends on: [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md), [`tent-probe-private-home`](design-tent-probe-private-home.md)

Report: `docs/research/trial-step3-rerun-cs-sbone.md`.

Findings that ask for a decision:

- Every tented start is refused on tenter v0.13.0: the write probe takes a directory of the private home for the host directory (note `tent-probe-private-home`).
- Step 3 is still owed on `cs` and `sbone`, and `lyt` has `shuttle.tenting` off: whether to rerun it, and turn `lyt` on again, once the probe is fixed.