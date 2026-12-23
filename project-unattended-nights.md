# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-23 19:56 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 6d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **One away button per orch that both the auto mode and Slack follow**<br>• While the operator is away an orch at full asks nothing it may settle itself, and Slack carries only knock-offs and answers to the operator; away is set per orch, and lym keeps that orch told across compact, distill and refresh | [`away-for-auto-and-slack`](design-away-for-auto-and-slack.md) | darn · solid | halted · Code-Bouncer | neve | `B [2]` | 1h<br>55m | slack, orch, reed, dobby |
