# P0 Root: entries under no project

Rendered 2026-12-19 08:56 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Cost-baseline gate halts a run for a 0.1 s CPU overshoot** | [`cost-baseline-gate-noise-floor`](design-cost-baseline-gate-noise-floor.md) | darn · light | Darn-Write | neve | `B [2]` | 11h<br>7m | gate, shed |
| T9 | **Dobby resumes a run already failed by a beam stop's resumable end** | [`beam-stop-strand-followup-637556`](design-beam-stop-strand-followup-637556.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 14h<br>14h | dobby |
| T10 | **Review fix proposed a login-file placement that tenter refuses** | [`review-fix-login-file-rule`](design-review-fix-login-file-rule.md) | darn · light | landing · Finalize | neve | `B [2]` | 11h<br>11h | burler, stencil |
| T11 | **Revive misreads Claude Code's new API-error retry prompt as a draft** | [`api-retry-prompt-new-wording`](design-api-retry-prompt-new-wording.md) | darn · light | Darn-Write | neve | `B [2]` | 6m<br>6m | shuttle, tender |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Red-first gate passes a bug fix whose diff changes only prose** | [`red-first-prose-only-pass`](design-red-first-prose-only-pass.md) | darn · light |  | 1 |  | 0m<br>0m | loom, stencil |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Hold an in-process pass's network calls under a pause**<br>• No pause holds or marks the git and GitHub calls of a pass the dobby runs in its own process | [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md) | darn · solid | T9 |  |  | 13h<br>13h | dobby, tender |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Contain a panic in a goroutine an in-process pass starts**<br>• A panic in a goroutine a pass starts ends the dobby; a recovered pass panic leaves its file locks held | [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md) | darn · solid | T9<br>T13 |  |  | 13h<br>13h | dobby, batten |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Tenter session_bytes notice names no program, run or hub, and repeats every few seconds** | [`tenter-bytes-notice-names-no-run`](design-tenter-bytes-notice-names-no-run.md) | darn · solid | T6<br>T4<br>T5<br>T3 |  |  | 11h<br>11h | shuttle, creel |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Measure whole-tree tier 0, 1 and 2 wall times on Neve alone and on Septim** | [`bench-tier-times-neve-septim`](design-bench-tier-times-neve-septim.md) | darn · driver |  |  |  | 0m<br>0m | gate, farm |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R3 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | T6 |  | 13h<br>13h | shuttle |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>4d | codex, shuttle |
| E2 |  | **Bound how long a replaced binary holds every pass**<br>• Once a replaced lym binary is seen, no pass starts until every pass in flight ends | [`dobby-reexec-hold-bound`](design-dobby-reexec-hold-bound.md) |  | 13h<br>13h | dobby |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Keep one board entry per recurring friction, with a count of the runs it stopped**<br>• Fold a repeat stop into its open entry by lym code and count it, so recurring friction shows on the board | [`recurring-friction-one-entry`](design-recurring-friction-one-entry.md) |  | 15h<br>15h | board, selfreport, dobby |
