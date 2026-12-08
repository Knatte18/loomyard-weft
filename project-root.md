# P0 Root: entries under no project

Rendered 2026-12-08 09:37 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Drift judge guard blames the judge for config changes it did not make**<br>• The drift judge guard halts on config changes made outside the judge or by lym reconcile, with no way to accept them. | [`drift-judge-guard-attribution`](design-drift-judge-guard-attribution.md) | darn · solid | Darn-Write | neve | `A [1]` | 6m<br>4m | drift, reconcile, config |
| T2 | **Dobby reports runs a live batten driver handles as failing or stuck**<br>• The prime dobby drives beam members and counts live-driver refusals as failures; run watch forwards stops the driver retries itself. | [`dobby-live-driver-noise`](design-dobby-live-driver-noise.md) | darn · solid | Darn-Write | neve | `A [1]` | 6m<br>4m | dobby, batten, orch |
| T3 | **loom decision add: a --decision that opens with a code fence breaks the record's section check** | [`decision-add-leading-fence`](design-decision-add-leading-fence.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 6m<br>6m | loom, parsers |

## Ready (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **A darn run with an empty diff ends done and loses a report kept only in its change description** | [`empty-diff-run-loses-report`](design-empty-diff-run-loses-report.md) | darn · light |  | 1 |  | 6m<br>6m | darn, landing |
| T5 | **Arbiter holds a decision escalation the parent has already settled** | [`parent-overrides-arbiter-hold`](design-parent-overrides-arbiter-hold.md) | darn · light |  | 2 |  | 6m<br>6m | arbiter, loom |
| T6 | **Raddle splits a Sketch into too many, too small tasks** | [`raddle-fewer-larger-tasks`](design-raddle-fewer-larger-tasks.md) | darn · light |  | 3 |  | 6m<br>6m | stencil, shed |
| T7 | **Landing queue: a run reaching Finalize seconds after the lock holder starts gating never joins its batch** | [`landing-batch-late-arrival`](design-landing-batch-late-arrival.md) | darn · solid |  | 4 |  | 6m<br>6m | landing |
| T9 | **Autonomy sends one late, batched draft offer instead of one per write**<br>• The autonomy module fires a draft-offer per board write at once; offer each draft once, after a quiet window, batched. | [`autonomy-draft-offer-calm`](design-autonomy-draft-offer-calm.md) | darn · light |  | 5 |  | 2m<br>2m | orch, dobby |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Finalize gate never narrows: a one-line change runs every landing tier whole** | [`finalize-gate-scales-with-change`](design-finalize-gate-scales-with-change.md) | darn · solid | T7 |  |  | 6m<br>4m | gate, landing, dotnet |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>17h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) |  | 15h<br>13h |  |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E3 |  | 24m<br>7m | shuttle, claude |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) | T10 |  | 16h<br>0m | reed, config |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 14h<br>14h | gate |
