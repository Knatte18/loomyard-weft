# P0 Root: entries under no project

Rendered 2026-12-13 15:25 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Record each fork transcript apart in the session usage record** | [`usage-records-per-fork`](design-usage-records-per-fork.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 30m<br>10m |  |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T6 | **Let a hub's runs write its own sandbox hubs' config and board** | [`sandbox-hub-writes-from-runs`](design-sandbox-hub-writes-from-runs.md) | darn · light | Describe | neve | `B [2]` | 27m<br>24m | board, config |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Guard the shared account links around tented sessions** | [`account-links-tent-guard`](design-account-links-tent-guard.md) | darn · light |  | 1 |  | 0m<br>0m | shuttle, claude |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 28m<br>28m | board, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>5d | codex, claude |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Grant the owning hub's tented runs its sandbox hubs' paths** | [`sandbox-hub-writ-followup-5fdd82`](design-sandbox-hub-writ-followup-5fdd82.md) |  |  | 0m<br>0m | shuttle, config |
| E4 |  | **Grant loomyard's tented agents the whole lyt hub** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 27m<br>27m | shuttle |
| E6 |  | **Refuse sandbox-permitted writes to a hub's creel module** | [`sandbox-hub-writ-followup-f53f3c`](design-sandbox-hub-writ-followup-f53f3c.md) |  |  | 0m<br>0m | config, creel |
