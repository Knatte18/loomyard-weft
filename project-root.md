# P0 Root: entries under no project

Rendered 2026-12-19 09:23 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Cost-baseline gate halts a run for a 0.1 s CPU overshoot** | [`cost-baseline-gate-noise-floor`](design-cost-baseline-gate-noise-floor.md) | darn · light | landing · Finalize | neve | `B [2]` | 11h<br>34m | gate, shed |
| T7 | **Red-first gate passes a bug fix whose diff changes only prose** | [`red-first-prose-only-pass`](design-red-first-prose-only-pass.md) | darn · light | landing · Finalize | neve | `B [2]` | 27m<br>27m | loom, stencil |
| T11 | **Refuse a run a helper script in another language than its repository's** | [`run-scripts-in-repo-language`](design-run-scripts-in-repo-language.md) | darn | Darn-Write | neve | `B [2]` | 3m<br>3m | loom, stencil |
| T12 | **Measure whole-tree tier 0, 1 and 2 wall times on Neve alone and on Septim** | [`bench-tier-times-neve-septim`](design-bench-tier-times-neve-septim.md) | darn · driver | Code-Burler-Review | neve | `B [2]` | 27m<br>26m | gate, farm |
| T13 | **Hold an in-process pass's network calls under a pause**<br>• No pause holds or marks the git and GitHub calls of a pass the dobby runs in its own process | [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md) | darn · solid | Darn-Write | neve | `B [2]` | 13h<br>13h | dobby, tender |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Contain a panic in a goroutine an in-process pass starts**<br>• A panic in a goroutine a pass starts ends the dobby; a recovered pass panic leaves its file locks held | [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md) | darn · solid | T13 |  |  | 13h<br>13h | dobby, batten |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Tenter session_bytes notice names no program, run or hub, and repeats every few seconds** | [`tenter-bytes-notice-names-no-run`](design-tenter-bytes-notice-names-no-run.md) | darn · solid | T6<br>T4<br>T5<br>T3 |  |  | 11h<br>11h | shuttle, creel |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R3 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | T6 |  | 13h<br>13h | shuttle |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>4d | codex, shuttle |
| E2 |  | **Bound how long a replaced binary holds every pass**<br>• Once a replaced lym binary is seen, no pass starts until every pass in flight ends | [`dobby-reexec-hold-bound`](design-dobby-reexec-hold-bound.md) |  | 13h<br>13h | dobby |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Keep one board entry per recurring friction, with a count of the runs it stopped**<br>• Fold a repeat stop into its open entry by lym code and count it, so recurring friction shows on the board | [`recurring-friction-one-entry`](design-recurring-friction-one-entry.md) |  |  | 16h<br>16h | board, selfreport, dobby |
| F2 |  | **Decide on the findings of the whole-tree tier timing study**<br>• lym gate report cannot list per-run tier times, so tier 2 and the before comparison are unanswered | [`bench-tier-time-b4678b-decisions`](design-bench-tier-time-b4678b-decisions.md) | T12 |  | 2m<br>2m |  |
