# P0 Root: entries under no project

Rendered 2026-12-08 10:57 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Arbiter holds a decision escalation the parent has already settled** | [`parent-overrides-arbiter-hold`](design-parent-overrides-arbiter-hold.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | arbiter, loom |
| T7 | **Landing queue: a run reaching Finalize seconds after the lock holder starts gating never joins its batch** | [`landing-batch-late-arrival`](design-landing-batch-late-arrival.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | landing |
| T9 | **Autonomy sends one late, batched draft offer instead of one per write**<br>• The autonomy module fires a draft-offer per board write at once; offer each draft once, after a quiet window, batched. | [`autonomy-draft-offer-calm`](design-autonomy-draft-offer-calm.md) | darn · light | starting · Worktree-Create | neve |  | 1h<br>1h | orch, dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Farm dotnet fixture test fails when the fixture runtime crashes on the farm** | [`farm-dotnet-fixture-clr-crash`](design-farm-dotnet-fixture-clr-crash.md) | darn · light |  | 1 |  | 59m<br>59m | gate, farm, dotnet |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Finalize gate never narrows: a one-line change runs every landing tier whole** | [`finalize-gate-scales-with-change`](design-finalize-gate-scales-with-change.md) | darn · solid | T7 |  |  | 1h<br>1h | gate, landing, dotnet |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>19h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) |  | 16h<br>14h |  |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 1h<br>1h | shuttle, claude |
| E4 |  | **Make a bench or study darn run's report land as a file** | [`empty-diff-run-l-followup-a6354f`](design-empty-diff-run-l-followup-a6354f.md) |  |  | 30m<br>30m | darn |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 15h<br>15h | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **Raddle splits a Sketch into too many, too small tasks** | [`raddle-fewer-larger-tasks`](design-raddle-fewer-larger-tasks.md) |  | 1h<br>1h | stencil, shed |
