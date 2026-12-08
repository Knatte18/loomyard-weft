# P0 Root: entries under no project

Rendered 2026-12-08 11:26 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Landing queue: a run reaching Finalize seconds after the lock holder starts gating never joins its batch** | [`landing-batch-late-arrival`](design-landing-batch-late-arrival.md) | darn · solid | landing · Finalize | neve | `A [1]` | 1h<br>1h | landing |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Finalize gate never narrows: a one-line change runs every landing tier whole** | [`finalize-gate-scales-with-change`](design-finalize-gate-scales-with-change.md) | darn · solid | T7 |  |  | 1h<br>1h | gate, landing, dotnet |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>19h | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Make a bench or study darn run's report land as a file** | [`empty-diff-run-l-followup-a6354f`](design-empty-diff-run-l-followup-a6354f.md) |  | 58m<br>58m | darn |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 16h<br>16h | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T9 | **Autonomy sends one late, batched draft offer instead of one per write**<br>• The autonomy module fires a draft-offer per board write at once; offer each draft once, after a quiet window, batched. | [`autonomy-draft-offer-calm`](design-autonomy-draft-offer-calm.md) |  | 1h<br>1h | orch, dobby |
