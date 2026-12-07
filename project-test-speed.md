# P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call

Rendered 2026-12-07 10:11 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-speed`](design-test-speed.md) · Age 20h · Owner `neve`

Built from `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. The operator wants every package's tests fast (operator, 2026-12-05): fabricengine went from about 2 min to under 20 s, and the other slow packages follow.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Re-measure internal/loomcli tier1 under load and cut what still misses** | [`loomcli-tier1-sp-followup-4f9a06`](design-loomcli-tier1-sp-followup-4f9a06.md) | darn · research | starting · Worktree-Create | neve |  | 1h<br>32m | loom, testkit |
