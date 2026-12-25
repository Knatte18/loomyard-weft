# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-25 11:27 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **DevServeKeepsItsOwnPortAndTheDevMarks fails when another process takes its port**<br>• The test frees a port and binds it again, and failed once on a busy farm | [`hubview-port-test-flake`](design-hubview-port-test-flake.md) | darn · light | starting · Worktree-Create | neve |  | 12m<br>12m | testkit |
