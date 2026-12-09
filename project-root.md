# P0 Root: entries under no project

Rendered 2026-12-09 08:11 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **B**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Keep seven-day headroom on the orchs account for the orchs**<br>• Auto task sessions avoid the account the orchs run on once its seven-day window passes a reserve threshold | [`orch-account-reserve`](design-orch-account-reserve.md) | darn · light | landing · Finalize | neve | `B [2]` | 22m<br>22m | shuttle |
| T3 | **Rank cuts to run sessions setup context by source**<br>• Measure each run roles ~29k setup tokens by source and rank what can go | [`setup-context-cut-study`](design-setup-context-cut-study.md) | darn · research | Darn-Write | neve | `B [2]` | 16m<br>16m | stencil, shuttle |
| T4 | **Push per hub per interval: one git push per remote carrying every owed branch** | [`push-per-hub`](design-push-per-hub.md) | darn · solid | landing · Finalize | neve | `B [2]` | 59m<br>59m | fabric |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Measure lens overlap per fan and whether fans can shrink**<br>• Find which lenses in each review and fix fan raise the same findings, and rewrite lens texts so fewer forks cover them | [`lens-fan-overlap`](design-lens-fan-overlap.md) | darn · research |  | 1 |  | 14m<br>13m | burler, stencil |
| T6 | **Bench lean arras against darn on cost and blind-judged quality**<br>• Two landed tasks re-run as darn (Opus writer) and lean arras (one-shot Opus plan, Sonnet Weaver), perch off, quality judged blind | [`lean-arras-vs-darn-bench`](design-lean-arras-vs-darn-bench.md) | darn · research |  | 2 |  | 2m<br>2m | weaver, loom |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>1d | codex, claude |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Push on milestones with a max-age fallback**<br>• Push a hub round when a row ends, a run lands or stops, or the board changes, and at the latest every ~10 min, instead of on a timer | [`push-on-milestones`](design-push-on-milestones.md) | T4 |  | 46m<br>46m | fabric |
| E4 |  | **Machine-wide backoff per host on network failures**<br>• A connection reset or timeout against a host makes every pusher and git call on the machine to that host wait, starting ~2 min and doubling | [`push-host-backoff`](design-push-host-backoff.md) | T4 |  | 46m<br>46m | fabric |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 1d<br>1d | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Find why the first fork of a fan misses the parents cache**<br>• The first fork rewrites the parents whole context; 10% of a weeks spend. Find the cause and the fix | [`fork-cache-miss-cause`](design-fork-cache-miss-cause.md) |  | 17m<br>17m | shuttle, burler |
