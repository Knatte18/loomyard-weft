# P0 Root: entries under no project

Rendered 2026-12-15 16:48 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Stop outsider issues at intake, before the board** | [`intake-outsider-before-board`](design-intake-outsider-before-board.md) | darn · light | Darn-Write | neve | `A [1]` | 15m<br>15m | board, dobby |
| T4 | **Orch watcher keeps the old context thresholds after lym config orch changes them** | [`orch-watcher-stale-thresholds`](design-orch-watcher-stale-thresholds.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 24m<br>19m | orch, config, creel |
| T11 | **Retire the login-replaced death cause and the ahead-of-expiry restarts of confined sessions**<br>• Under the login-injecting agent policy no tented session holds its login read-only, so the login-replaced death never fires | [`tent-login-replaced-death-retire`](design-tent-login-replaced-death-retire.md) | darn · light | landing · Finalize | neve | `A [1]` | 56m<br>56m | shuttle, claude, shed |
| T12 | **Format step finds ruff only in the worktree root's .venv, so uv projects in subfolders are never formatted** | [`format-ruff-nested-uv-venv`](design-format-ruff-nested-uv-venv.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 24m<br>19m | gate, lint, profiles |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **A defer reply to a hard orch cycle is dropped without telling the orch**<br>• The orch believes a hard cycle is deferred until it times out | [`orch-refused-defer-silent`](design-orch-refused-defer-silent.md) | darn · light | T4 |  |  | 13m<br>12m |  |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing** | [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md) | darn · light | T3<br>T10 |  |  | 2h<br>1h | creel, orch |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A live darn session is read as dead (process-gone), so creel delivers it no mail** | [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md) | darn · light | T3<br>T10<br>T2 |  |  | 2h<br>1h | tender, creel, darn, loom, reed |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 9d<br>8h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 2d<br>2d | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Review any remote branch, PR or not, in its own pair and session** | [`review-branch-own-session`](design-review-branch-own-session.md) |  | 2m<br>2m | fabric, reed, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T13 | **Root-driven beam keeps opening a console window for its own worktree** | [`root-beam-no-console-window`](design-root-beam-no-console-window.md) |  | 24m<br>19m | reed, termwindow, pawl |
