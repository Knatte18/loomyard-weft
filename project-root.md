# P0 Root: entries under no project

Rendered 2026-12-13 15:04 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Capture the goroutine stacks of a stalled pusher before the takeover ends it** | [`pusher-stall-stack-capture`](design-pusher-stall-stack-capture.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>29m | board, fabric |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T4 | **Split lym report cost by role and model** | [`cost-report-role-model`](design-cost-report-role-model.md) | darn · light | landing · Finalize | neve | `A [1]` | 12m<br>12m |  |
| T6 | **Let a hub's runs write its own sandbox hubs' config and board** | [`sandbox-hub-writes-from-runs`](design-sandbox-hub-writes-from-runs.md) | darn · light | Darn-Write | neve | `A [1]` | 6m<br>4m | board, config |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 7m<br>7m | board, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>5d | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Record each fork transcript apart in the session usage record** | [`usage-records-per-fork`](design-usage-records-per-fork.md) | T4 |  | 9m<br>9m |  |
| E4 |  | **Grant loomyard's tented agents the whole lyt hub** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 6m<br>6m | shuttle |
