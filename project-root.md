# P0 Root: entries under no project

Rendered 2026-12-16 19:22 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Triage at full releases its tasks and takes notes that wait**<br>• At beam.autonomy full the triage agent turns waiting notes into tasks with depends_on and releases each task itself, bar feature | [`triage-full-releases`](design-triage-full-releases.md) | darn · solid | landing · Finalize | neve | `B [2]` | 33m<br>33m | dobby, orch |
| T10 | **Find the stalls the dobby stall watch missed**<br>• Read two weeks of run records and hub events for runs that stood stalled with no nudge, chase or piecer, and name each cause | [`stall-watch-holes`](design-stall-watch-holes.md) | darn · research | landing · Finalize | neve | `A [1]` | 14m<br>14m | dobby |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 52m<br>51m | drift, shuttle |
| T12 | **Make full autonomy a module that works through lym verbs**<br>• Run machinery becomes core at every level; full becomes one module that does board work through lym verbs and mails the orch | [`autonomy-full-module`](design-autonomy-full-module.md) | motif | T4<br>T10 |  |  | 18m<br>13m | dobby, orch, arbiter, shed |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 52m<br>51m | shuttle, shed |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 52m<br>50m | shed |

## Bugs (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **The chase of a halted batten run names no batten verb**<br>• The orch resumed the child, read the chase as settled, and the batten stop stood 808 minutes | [`batten-halt-chase-wrong-verb`](design-batten-halt-chase-wrong-verb.md) | T10 |  | 1m<br>1m | dobby, batten |
| B2 |  | **A pause lym sets itself holds the stall watch off without end**<br>• The push check paused a run, and it stood 66 and 166 minutes with no nudge, chase or notice | [`lym-pause-holds-stall-watch`](design-lym-pause-holds-stall-watch.md) | T10 |  | 1m<br>1m | dobby, tender |
| B3 |  | **A standing stall is told once and then never again**<br>• After one chase and at most one post the dobby is silent however long the run stands | [`stall-told-once-then-silent`](design-stall-told-once-then-silent.md) | T10 |  | 1m<br>1m | dobby |
| B4 |  | **The hold a piecer is given is always refused**<br>• lym tender pause and revive let an agent act only on its own pair, and a piecer has none | [`piecer-hold-always-refused`](design-piecer-hold-always-refused.md) | T10 |  | 1m<br>1m | dobby, tender |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide what follows from the stall watch study**<br>• Four findings of the stall watch report ask for a decision | [`stall-watch-holes-decisions`](design-stall-watch-holes-decisions.md) | T10 |  | 1m<br>1m | dobby |
