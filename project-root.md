# P0 Root: entries under no project

Rendered 2026-12-15 16:28 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Keep the real Claude login outside tented sessions**<br>• Adopt tenter login injection: stand-in credentials in the session, real login read by the route | [`tent-login-outside-session`](design-tent-login-outside-session.md) | darn · solid | landing · Finalize | neve | `A [1]` | 3h<br>2h | fabric |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Orch watcher keeps the old context thresholds after lym config orch changes them** | [`orch-watcher-stale-thresholds`](design-orch-watcher-stale-thresholds.md) | darn · light |  | 1 |  | 5m<br>0m | orch, config, creel |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Retire the login-replaced death cause and the ahead-of-expiry restarts of confined sessions**<br>• Under the login-injecting agent policy no tented session holds its login read-only, so the login-replaced death never fires | [`tent-login-replaced-death-retire`](design-tent-login-replaced-death-retire.md) | darn · light | T1 |  |  | 36m<br>36m | shuttle, claude, shed |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing** | [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md) | darn · light | T3<br>T10 |  |  | 1h<br>52m | creel, orch |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A live darn session is read as dead (process-gone), so creel delivers it no mail** | [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md) | darn · light | T3<br>T10<br>T2 |  |  | 1h<br>52m | tender, creel, darn, loom, reed |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Format step finds ruff only in the worktree root's .venv, so uv projects in subfolders are never formatted** | [`format-ruff-nested-uv-venv`](design-format-ruff-nested-uv-venv.md) | darn · light |  |  |  | 5m<br>0m | gate, lint, profiles |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B3 |  | **Root-driven beam keeps opening a console window for its own worktree** | [`root-beam-no-console-window`](design-root-beam-no-console-window.md) |  | 4m<br>4m | reed, termwindow, pawl |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 9d<br>7h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 2d<br>2d | shuttle |
