# P0 Root: entries under no project

Rendered 2026-12-17 08:01 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | landing · Finalize | neve | `B [2]` | 13h<br>13h | drift, shuttle |
| T18 | **Find every instruction lym states more than once, and plan one shared text for each** | [`one-instruction-per-job`](design-one-instruction-per-job.md) | darn · research | landing · Finalize | neve | `A [1]` | 11h<br>11h | stencil, orch, heddle, pattern |
| T20 | **A tented task cannot commit on a hub whose host git policy is not approved**<br>• Turning shuttle.tenting on accepts the hub; the refusal comes only at the first commit | [`tenting-git-policy-missing`](design-tenting-git-policy-missing.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 55m<br>33m | shuttle, git |

## Ready (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **An approved host git policy still refused a tented commit**<br>• On sbone the commit was refused for a missing namespaces layer after the policy was approved | [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md) | darn · light |  | 3 |  | 35m<br>27m | shuttle, git |
| T21 | **A drift config left holding {skip_file} halts Preflight after a reinterpretation**<br>• The repair is a hub-wide write only the hub prime or a sandbox writer can make | [`drift-config-stale-reinterpret`](design-drift-config-stale-reinterpret.md) | darn · light |  | 1 |  | 47m<br>40m | drift, reconcile, config |
| T22 | **A shortname clash refuses hub-wide writes and names no verb to clear it**<br>• The refusal names the leftover clone but only the operator can remove it | [`dup-shortname-refusal-no-verb`](design-dup-shortname-refusal-no-verb.md) | darn · light |  | 2 |  | 55m<br>40m | creel, fabric |
| T28 | **Intake trusts the operator's other GitHub accounts listed in hub config**<br>• `beam: land_notice on` | [`intake-trusted-logins`](design-intake-trusted-logins.md) | darn · light |  | 4 |  | 1m<br>1m | board, config |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T2 |  |  | 13h<br>12h | shuttle, shed |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 13h<br>13h | shed |
| T23 | **A stuck tented writer or gate fixer is not recovered by a revive**<br>• A fixer blocked on a draft in its input box and a writer with an unanswered question were not recovered | [`tented-stuck-writer-no-revive`](design-tented-stuck-writer-no-revive.md) | darn · light | T5 |  |  | 55m<br>32m |  |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Run machinery runs at every level, and the orch settles a run's stops as one rule** | [`run-machinery-core`](design-run-machinery-core.md)<br>[Sketch](decision-run-machinery-core.md) | darn · light | T5<br>T6<br>T20 |  |  | 4m<br>4m | dobby, arbiter, shed, orch, loom, shuttle, stencil, pattern, docs |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off** | [`autonomy-two-levels`](design-autonomy-two-levels.md)<br>[Sketch](decision-autonomy-two-levels.md) | darn · light | T4<br>T21 |  |  | 4m<br>4m | dobby, reconcile, config, drift, loom, profiles, fabric, board, reed, shed, arbiter, orch, heddle, pattern, docs |

## Layer E (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Raddle filing line claims a parked task when none is** | [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md) | darn · light | T4<br>T10 |  |  | 3m<br>3m | loom |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T18<br>T11<br>T16<br>T17 |  |  | 11h<br>44m | heddle, docs |
| T24 | **lym board triage start and lym board release-offers, with the triage record the dobby concludes from** | [`board-triage-start-verb`](design-board-triage-start-verb.md)<br>[Sketch](decision-board-triage-start-verb.md) | darn · light | T10 |  |  | 4m<br>4m | board, dobby, batten, pattern, docs |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **The run relay as its own core package, with the user note for an operator-only step** | [`run-relay-split`](design-run-relay-split.md)<br>[Sketch](decision-run-relay-split.md) | darn · light | T4<br>T10<br>T24 |  |  | 4m<br>4m | dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | T25 |  |  | 4m<br>4m | dobby, board, orch, stencil, heddle, pattern, docs |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 35m<br>4m | dobby, orch, tender, hibernate |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12 |  |  | 2m<br>2m | dobby, loom |

## Layer J (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T27 |  |  | 2m<br>1m | dobby, claude |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | `draft` **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T11<br>T14<br>T15<br>T5<br>T6<br>T4<br>T10 |  |  | 1m<br>0m | gate, burler, shed |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **dotnet restore and build fail inside a tent on the C# hub**<br>• Tented drift capture and the run gate build both fail; a missing NuGet cache grant is the likely cause, not proven | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) |  | 55m<br>44m |  |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
| E3 |  | **lym drift defer on a sandbox hub is still refused to a tented run and to the listing hub orch**<br>• An untented run session of a listing hub is admitted since f42e5fb54; a tented one waits on the broker, and the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) |  | 55m<br>36m |  |
| E4 |  | **A task writer cannot set the profile of a task it files**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) |  | 47m<br>47m |  |

## Features (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decisions from the third tenter trial on lyt, cs and sbone**<br>• Report docs/research/area-trial-sandboxes-round-3.md: which findings ask for a call before tenting goes on | [`area-trial-sand-a8d11e-decisions`](design-area-trial-sand-a8d11e-decisions.md) |  |  | 55m<br>35m |  |
| F2 |  | **Decisions from the finalize and webster gate time study**<br>• Placement on Septim, the two-machine split, the Septim coverage gap, Neve parallelism and the tmuxkit closure | [`finalize-webste-bac171-decisions`](design-finalize-webste-bac171-decisions.md) |  |  | 54m<br>54m |  |
| F3 |  | **Decisions from the study of instructions stated more than once**<br>• Five open calls and six tasks from docs/research/one-instruction-per-job.md | [`one-instruction-178ec6-decisions`](design-one-instruction-178ec6-decisions.md) | T18 |  | 4m<br>4m | stencil, orch, heddle, pattern |
