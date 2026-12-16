# P0 Root: entries under no project

Rendered 2026-12-16 20:25 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Make full autonomy a module that works through lym verbs**<br>• Run machinery becomes core at every level; full becomes one module that does board work through lym verbs and mails the orch | [`autonomy-full-module`](design-autonomy-full-module.md) | motif | Discussion-Bouncer | neve | `B [2]` | 1h<br>1h | dobby, orch, arbiter, shed |
| T13 | **Stall watch: chase batten halts by their verb, chase lym-set pauses, tell a standing stall again**<br>• Fix causes 2, 3 and 4 of the stall watch study in internal/dobbyengine | [`stall-watch-fixes`](design-stall-watch-fixes.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>56m | dobby |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 1h<br>1h | drift, shuttle |
| T18 | **A run waiting on a step only the operator can take shows nowhere the operator looks** | [`operator-step-wait-unseen`](design-operator-step-wait-unseen.md) | darn · light | T12 |  |  | 12m<br>9m | dobby, orch |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 1h<br>56m | shuttle, shed |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 1h<br>1h | shed |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Skills only load shipped rule files; no skill is the source of a rule** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | motif · light | T4<br>T10<br>T11<br>T16<br>T17 |  |  | 0m<br>0m | heddle, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **One lym-wide rule set for what each entry type becomes, read by every agent that makes tasks** | [`entry-type-rule-set`](design-entry-type-rule-set.md) | darn · solid |  |  |  | 3m<br>1m | board, dobby, orch, stencil, heddle |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
