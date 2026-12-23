# P2 Remove tenter from Loomyard

Rendered 2026-12-23 07:25 UTC; every age below is as of then.
Under: [Board](README.md).

[`tenter-out-of-loomyard`](design-tenter-out-of-loomyard.md) · Age 16h · Owner `neve`

Loomyard drops all tenting while the new tenter is built on its own in the hub ten

Removes every trace of tenter and tenting from Loomyard, in steps that can partly run in parallel, on Neve without the farm (operator, 2026-12-22).
The note tenting-removal holds the steps.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.
