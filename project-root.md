# P0 Root: entries under no project

Rendered 2026-12-02 12:32 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Overview shows the implementer row's batches: cards, done, time, left**<br>• The overview shows each batch of Webster or Weaver with its cards, state, duration and how many remain | [`implementer-batch-progress`](design-implementer-batch-progress.md) | darn | Describe | neve |  | 2h<br>56m | webster, weaver, cli |
| T12 | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) | darn · light | landing · Finalize | neve |  | 21h<br>22m | board |
| T17 | **Research: why darn writers hand a red gate to the fixer far more often**<br>• 78% of darn runs needed the gate fixer since 2026-11-25 against 50%; find the causes in 30 runs | [`darn-red-gate-rate`](design-darn-red-gate-rate.md) | darn · docs | starting · Worktree-Create | neve |  | 39m<br>21m | loom, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) | darn · light | T2 |  |  | 2d<br>22m | webster |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn | T8 |  |  | 1d<br>22m | loom, dobby, batten, tender |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) | darn · solid | T25 |  |  | 1d<br>46m | fabric, shuttle |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) | motif |  |  |  | 48m<br>0m | config, loom, weaver, webster |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Enhancements (6)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 19h<br>19h | testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>21h | weaver |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  |  | 1d<br>1d | reed, testkit |
| E7 |  | **A very light jacquard: Opus medium planner with no plan review, then Weaver**<br>• A cheaper alternative to darn for settled designs: planner without plan review fork, Weaver implements | [`lean-jacquard`](design-lean-jacquard.md) |  |  | 39m<br>36m | loom, profiles, weaver |
| E8 |  | **Keep each gate fixer episode's start, end, outcome and reason durably** | [`fixer-outcome-record`](design-fixer-outcome-record.md) |  |  | 21m<br>21m | gate, report |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  |  | 21h<br>21h | claude, gate, testkit |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F6 |  | **Heddle renders skills such as board-policy, with repository rules beside lym defaults**<br>• Move board-policy into heddle as a rendered skill so a hub keeps its own board rules, the motif rule first | [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md) |  | 3h<br>3h | heddle, orch, board |
| F7 |  | **Projects carry a lane, and the dobby keeps a fast-lane project running**<br>• A project lane field such as fast makes the dobby keep one run going per fast-lane project and tell the orch when one runs dry | [`project-lanes`](design-project-lanes.md) |  | 3h<br>3h | board, dobby |
