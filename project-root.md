# P0 Root: entries under no project

Rendered 2026-12-16 20:33 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **One lym-wide rule set for what each entry type becomes, read by every agent that makes tasks** | [`entry-type-rule-set`](design-entry-type-rule-set.md) | darn · solid | Darn-Write | neve | `B [2]` | 11m<br>7m | board, dobby, orch, stencil, heddle |
| T12 | **Make full autonomy a module that works through lym verbs**<br>• Run machinery becomes core at every level; full becomes one module that does board work through lym verbs and mails the orch | [`autonomy-full-module`](design-autonomy-full-module.md) | motif | Discussion-Burler-Fix | neve | `B [2]` | 1h<br>1h | dobby, orch, arbiter, shed |
| T13 | **Held-back push notice during a landing in progress advises resume or rebase** | [`held-back-push-during-landing`](design-held-back-push-during-landing.md) | darn · light | Darn-Write | neve | `B [2]` | 2m<br>2m | landing, fabric |
| T20 | **Where finalize and webster gate time goes, and how to cut it** | [`finalize-webster-gate-time`](design-finalize-webster-gate-time.md) | darn · research | Darn-Write | neve | `B [2]` | 3m<br>3m | gate, webster |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 2h<br>2h | drift, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 2h<br>1h | shuttle, shed |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 2h<br>2h | shed |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Skills only load shipped rule files; no skill is the source of a rule** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T4<br>T10<br>T11<br>T16<br>T17 |  |  | 8m<br>2m | heddle, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | `draft` **Find every instruction lym states more than once, and plan one shared text for each** | [`one-instruction-per-job`](design-one-instruction-per-job.md) | darn · research | T4 |  |  | 0m<br>0m | stencil, orch, heddle, pattern |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
