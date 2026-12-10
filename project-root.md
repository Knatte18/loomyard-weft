# P0 Root: entries under no project

Rendered 2026-12-10 14:58 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **loomcli queued Finalize tests as four flows over registered templates, their rules at tier0 in landingshed** | [`ts-loomcli-queue-flows`](design-ts-loomcli-queue-flows.md)<br>[Sketch](decision-ts-loomcli-queue-flows.md) | darn · solid | Darn-Write | neve | `B [2]` | 2h<br>2h | loom, landing, docs |
| T5 | **Ship the general orch rules in lym and drop the per-machine heddle layer** | [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md) | darn · light | Darn-Write | neve | `A [1]` | 7h<br>2h | heddle |
| T6 | **Find every one-hour or switched prompt-cache lifetime that costs without need** | [`cache-ttl-audit`](design-cache-ttl-audit.md) | darn · research | Darn-Write | neve | `A [1]` | 24m<br>23m | shuttle, claude |
| T7 | **Send the orch the skill-load turn after every compact** | [`orch-skill-load-after-compact`](design-orch-skill-load-after-compact.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>2h | orch, shuttle |
| T9 | **Let the prime orch and dobby drive a beam with no orch of its own** | [`root-driven-beam`](design-root-driven-beam.md) | darn · solid | Darn-Write | neve | `A [1]` | 1h<br>1h | dobby, board, orch, workspaces |
| T10 | **Bench the Discussion, Plan and Code-Review fans on Sonnet against Opus** | [`sonnet-fan-bench`](design-sonnet-fan-bench.md) | darn · research | Darn-Write | neve | `A [1]` | 28m<br>28m | burler, lenses |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **loomcli parent push flows split in parallel, owed-tip and failed-push rules to runpusher, hub-tested rules to loomcore** | [`ts-loomcli-parent-push`](design-ts-loomcli-parent-push.md)<br>[Sketch](decision-ts-loomcli-parent-push.md) | darn · light | T2 |  |  | 2h<br>2h | loom, docs |
| T8 | **Cut lym's shipped heddle texts by the prose cut test** | [`heddle-text-cut`](design-heddle-text-cut.md) | darn · docs | T5<br>T7 |  |  | 2h<br>2h | heddle, orch |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **loomcli remaining tier1 tests as one broad test per family, the rig, a builder-call cap and the package figures** | [`ts-loomcli-families`](design-ts-loomcli-families.md)<br>[Sketch](decision-ts-loomcli-families.md) | darn · light | T3 |  |  | 2h<br>2h | loom, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Merge the hub config layer and P0's config into one** | [`drop-hub-max-runs`](design-drop-hub-max-runs.md) | darn · light | T9 |  |  | 19m<br>0m | dobby, config, reconcile |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>2d | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Hub-event commits on the board branch get no pusher, so the dobby's 'not yet on origin' notice repeats every 30 minutes** | [`hub-events-commits-unpushed`](design-hub-events-commits-unpushed.md) |  | 5h<br>26m | dobby, board, fabric |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Re-measure gatecli task-gate tier1 at a quiet load** | [`ts-gatecli-task-followup-10b2e5`](design-ts-gatecli-task-followup-10b2e5.md) |  | 5h<br>5h | gate, testkit |
| E4 |  | **Keep each beam's config in its weft and drop the hub config layer** | [`config-in-weft`](design-config-in-weft.md) |  | 10m<br>10m | config, dobby, reconcile, fabric |
| E5 |  | **Rewrite a root-driven beam's description and word its Beam-Await notices for the dobby that drives it** | [`root-driven-beam-describer`](design-root-driven-beam-describer.md) |  | 1m<br>1m | dobby |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>5h | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Drop the code-tests lens and run the Code perch for one round** | [`perch-cost-followup`](design-perch-cost-followup.md) |  | 2h<br>1h | lenses, burler, profiles |
