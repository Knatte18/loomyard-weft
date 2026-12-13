# P0 Root: entries under no project

Rendered 2026-12-13 16:37 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Wait on another hub entry or an operator step through depends_on** | [`cross-hub-depends-on`](design-cross-hub-depends-on.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 58m<br>49m | board, dobby |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T6 | **Make a lone triaged note a task on its first line** | [`triage-lone-note-at-once`](design-triage-lone-note-at-once.md) | darn · light | landing · Finalize | neve | `A [1]` | 16m<br>16m | orch, stencil |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 1h<br>1h | board, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>6d | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Send a triage line after a quiet period and after the filing run ends**<br>• Batch triage by quiet period and run end, not by a fixed wait from each note | [`triage-quiet-period`](design-triage-quiet-period.md) | T6 |  | 13m<br>13m | orch |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 1h<br>21m | shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **Refuse sandbox-permitted writes to a hub's creel module** | [`sandbox-hub-writ-followup-f53f3c`](design-sandbox-hub-writ-followup-f53f3c.md) |  | 1h<br>1h | config, creel |
