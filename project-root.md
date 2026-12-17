# P0 Root: entries under no project

Rendered 2026-12-17 07:26 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **One lym-wide rule set for what each entry type becomes, read by every agent that makes tasks** | [`entry-type-rule-set`](design-entry-type-rule-set.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 11h<br>11h | board, dobby, orch, stencil, heddle |

## Ready (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Make full autonomy a module that works through lym verbs**<br>• Run machinery becomes core at every level; full becomes one module that does board work through lym verbs and mails the orch | [`autonomy-full-module`](design-autonomy-full-module.md)<br>[Sketch](decision-autonomy-full-module.md) | raddle |  | 1 |  | 12h<br>17m | dobby, orch, arbiter, shed |
| T20 | **A tented task cannot commit on a hub whose host git policy is not approved**<br>• Turning shuttle.tenting on accepts the hub; the refusal comes only at the first commit | [`tenting-git-policy-missing`](design-tenting-git-policy-missing.md) | darn · light |  | 2 |  | 20m<br>6m | shuttle, git |
| T21 | **A drift config left holding {skip_file} halts Preflight after a reinterpretation**<br>• The repair is a hub-wide write only the hub prime or a sandbox writer can make | [`drift-config-stale-reinterpret`](design-drift-config-stale-reinterpret.md) | darn · light |  | 3 |  | 12m<br>6m | drift, reconcile, config |
| T22 | **A shortname clash refuses hub-wide writes and names no verb to clear it**<br>• The refusal names the leftover clone but only the operator can remove it | [`dup-shortname-refusal-no-verb`](design-dup-shortname-refusal-no-verb.md) | darn · light |  | 4 |  | 20m<br>6m | creel, fabric |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 12h<br>12h | drift, shuttle |
| T18 | **Find every instruction lym states more than once, and plan one shared text for each** | [`one-instruction-per-job`](design-one-instruction-per-job.md) | darn · research | T4 |  |  | 10h<br>10h | stencil, orch, heddle, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 12h<br>11h | shuttle, shed |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 12h<br>12h | shed |
| T23 | **A stuck tented writer or gate fixer is not recovered by a revive**<br>• A fixer blocked on a draft in its input box and a writer with an unanswered question were not recovered | [`tented-stuck-writer-no-revive`](design-tented-stuck-writer-no-revive.md) | darn · light | T5 |  |  | 20m<br>0m |  |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T18<br>T4<br>T10<br>T11<br>T16<br>T17 |  |  | 11h<br>9m | heddle, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | `draft` **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T12<br>T4 |  |  | 0m<br>0m | dobby, orch, tender, hibernate |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **An approved host git policy still refused a tented commit**<br>• On sbone the commit was refused for a missing namespaces layer after the policy was approved | [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md) |  | 0m<br>0m |  |
| B2 |  | **dotnet restore and build fail inside a tent on the C# hub**<br>• Tented drift capture and the run gate build both fail; a missing NuGet cache grant is the likely cause, not proven | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) |  | 20m<br>10m |  |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 10d<br>1d | codex, shuttle |
| E3 |  | **lym drift defer on a sandbox hub is still refused to a tented run and to the listing hub orch**<br>• An untented run session of a listing hub is admitted since f42e5fb54; a tented one waits on the broker, and the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) | T10 |  | 20m<br>1m |  |
| E4 |  | **A task writer cannot set the profile of a task it files**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) |  |  | 12m<br>12m |  |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decisions from the third tenter trial on lyt, cs and sbone**<br>• Report docs/research/area-trial-sandboxes-round-3.md: which findings ask for a call before tenting goes on | [`area-trial-sand-a8d11e-decisions`](design-area-trial-sand-a8d11e-decisions.md) | T3 |  | 20m<br>0m |  |
| F2 |  | **Decisions from the finalize and webster gate time study**<br>• Placement on Septim, the two-machine split, the Septim coverage gap, Neve parallelism and the tmuxkit closure | [`finalize-webste-bac171-decisions`](design-finalize-webste-bac171-decisions.md) |  |  | 19m<br>19m |  |
