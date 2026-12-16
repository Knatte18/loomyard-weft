# P0 Root: entries under no project

Rendered 2026-12-16 19:00 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Triage at full releases its tasks and takes notes that wait**<br>• At beam.autonomy full the triage agent turns waiting notes into tasks with depends_on and releases each task itself, bar feature | [`triage-full-releases`](design-triage-full-releases.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 11m<br>11m | dobby, orch |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 29m<br>28m | drift, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 29m<br>28m | shuttle, shed |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 29m<br>28m | shed |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
