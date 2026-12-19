# P3 Neve and Septim run full auto overnight with no one watching

Rendered 2026-12-19 09:36 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 1d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Relay answerer settles a decision the run's records already imply, and lym records it** | [`answerer-records-decision`](design-answerer-records-decision.md) | darn · solid | halted · Code-Burler-Fix | neve | `B [2]` | 31m<br>31m | dobby, loom |
