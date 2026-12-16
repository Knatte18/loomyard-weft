# P0 Root: entries under no project

Rendered 2026-12-16 20:13 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Make full autonomy a module that works through lym verbs**<br>• Run machinery becomes core at every level; full becomes one module that does board work through lym verbs and mails the orch | [`autonomy-full-module`](design-autonomy-full-module.md) | motif | Discussion-Bouncer | neve | `B [2]` | 1h<br>1h | dobby, orch, arbiter, shed |
| T13 | **Stall watch: chase batten halts by their verb, chase lym-set pauses, tell a standing stall again**<br>• Fix causes 2, 3 and 4 of the stall watch study in internal/dobbyengine | [`stall-watch-fixes`](design-stall-watch-fixes.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 52m<br>44m | dobby |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 1h<br>1h | drift, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 1h<br>44m | shuttle, shed |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 1h<br>1h | shed |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | `draft` **A run waiting on a step only the operator can take shows nowhere the operator looks** | [`operator-step-wait-unseen`](design-operator-step-wait-unseen.md) | darn · light | T12<br>T13 |  |  | 0m<br>0m | dobby, orch |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Approve the host git policies of the cs and sbone hubs** | [`approve-cs-sbone-git-policies`](design-approve-cs-sbone-git-policies.md) |  | 1m<br>0m | tender |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
