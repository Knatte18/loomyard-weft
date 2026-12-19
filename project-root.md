# P0 Root: entries under no project

Rendered 2026-12-19 10:16 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Refuse a run a helper script in another language than its repository's** | [`run-scripts-in-repo-language`](design-run-scripts-in-repo-language.md) | darn | Code-Burler-Fix | neve | `A [1]` | 57m<br>57m | loom, stencil |
| T13 | **Hold an in-process pass's network calls under a pause**<br>• No pause holds or marks the git and GitHub calls of a pass the dobby runs in its own process | [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 14h<br>14h | dobby, tender |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Contain a panic in a goroutine an in-process pass starts**<br>• A panic in a goroutine a pass starts ends the dobby; a recovered pass panic leaves its file locks held | [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md) | darn · solid | T13 |  |  | 14h<br>14h | dobby, batten |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Tenter session_bytes notice names no program, run or hub, and repeats every few seconds** | [`tenter-bytes-notice-names-no-run`](design-tenter-bytes-notice-names-no-run.md) | darn · solid | T6<br>T5 |  |  | 12h<br>12h | shuttle, creel |
| T15 | **Pusher writes .lym at the worktree root: the anchor falls back to root before its record exists**<br>• A location resolved before .lym-anchor is written falls back to the worktree root, so the pusher can write .lym there and block Preflight | [`anchor-root-fallback`](design-anchor-root-fallback.md) | darn · solid | T6 |  |  | 29m<br>28m | cwd, fabric |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Carry an in-process pass's gate to its board sync, records push, owner pull and registration**<br>• A pause still lets a few network calls of a pass the dobby runs in process go out unheld and unmarked | [`dobby-pass-gate-remaining-calls`](design-dobby-pass-gate-remaining-calls.md) | darn · solid | T13<br>T14<br>T1 |  |  | 37m<br>37m | dobby, tender, batten, board, landing |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile** | [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md) | darn · solid | T13<br>T14<br>T1<br>T2 |  |  | 5m<br>4m | dobby, batten, landing |

## Operator steps (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Operator step for peer-machines-live-trial, asked in question #9829** | [`step-peer-machines-live-e65dc38c`](design-step-peer-machines-live-e65dc38c.md) |  | 25m<br>25m |  |
| U3 |  | **Operator step for peer-machines-live-trial, asked in question #9844** | [`step-peer-machines-live-77bf6d4b`](design-step-peer-machines-live-77bf6d4b.md) |  | 1m<br>1m |  |
| U4 |  | **Operator step for peer-machines-live-trial, asked in question #9852** | [`step-peer-machines-live-862009c9`](design-step-peer-machines-live-862009c9.md) |  | 0m<br>0m |  |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R3 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | T6 |  | 14h<br>14h | shuttle |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>4d | codex, shuttle |
| E2 |  | **Bound how long a replaced binary holds every pass**<br>• Once a replaced lym binary is seen, no pass starts until every pass in flight ends | [`dobby-reexec-hold-bound`](design-dobby-reexec-hold-bound.md) |  | 14h<br>14h | dobby |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Keep one board entry per recurring friction, with a count of the runs it stopped**<br>• Fold a repeat stop into its open entry by lym code and count it, so recurring friction shows on the board | [`recurring-friction-one-entry`](design-recurring-friction-one-entry.md) |  | 17h<br>17h | board, selfreport, dobby |
| F2 |  | **Decide on the findings of the whole-tree tier timing study**<br>• lym gate report cannot list per-run tier times, so tier 2 and the before comparison are unanswered | [`bench-tier-time-b4678b-decisions`](design-bench-tier-time-b4678b-decisions.md) |  | 55m<br>55m |  |
