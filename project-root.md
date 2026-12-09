# P0 Root: entries under no project

Rendered 2026-12-09 07:35 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Push per hub per interval: one git push per remote carrying every owed branch** | [`push-per-hub`](design-push-per-hub.md) | darn · solid | Darn-Write | neve | `A [1]` | 23m<br>23m | fabric |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>1d | codex, claude |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Fast-forward a beam only behind its parent at landing** | [`merge-parent-fas-followup-df6e54`](design-merge-parent-fas-followup-df6e54.md) |  |  | 23m<br>23m | landing, pawl |
| E3 |  | **Push on milestones with a max-age fallback**<br>• Push a hub round when a row ends, a run lands or stops, or the board changes, and at the latest every ~10 min, instead of on a timer | [`push-on-milestones`](design-push-on-milestones.md) | T4 |  | 10m<br>10m | fabric |
| E4 |  | **Machine-wide backoff per host on network failures**<br>• A connection reset or timeout against a host makes every pusher and git call on the machine to that host wait, starting ~2 min and doubling | [`push-host-backoff`](design-push-host-backoff.md) | T4 |  | 10m<br>10m | fabric |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 1d<br>1d | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Study where the Claude spend goes, per hub, role, row, model and cache** | [`cost-where-spend-goes`](design-cost-where-spend-goes.md) |  | 27m<br>27m | report |
