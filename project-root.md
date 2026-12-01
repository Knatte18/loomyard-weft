# P0 Root: entries under no project

Rendered 2026-12-01 15:06 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **5**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 1d<br>1d |  |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  | 23h<br>6h | loom, dobby, batten, tender |

## Research (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | T37 | 1d<br>1d | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 13d<br>13d | shuttle |

## Bugs (9)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 1d<br>5h | testkit |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 1d<br>1d | loom |
| B8 |  | **The farm connection silence bound may drop a loaded farm and send calls local** | [`farm-silence-drops-loaded-farm`](design-farm-silence-drops-loaded-farm.md) |  | 36m<br>36m | gate |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) |  | 22h<br>22h | shuttle, pattern |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) |  | 20h<br>9m | termwindow, desktop |
| B19 |  | **Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit** | [`gate-fixer-overlaps-writer`](design-gate-fixer-overlaps-writer.md) |  | 6h<br>6h | darn, shuttle, loom |
| B28 |  | **cold gate fixer: changed behaviour to satisfy a guard with a stale allowlist entry** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) |  | 6h<br>6h | gate |
| B34 |  | **heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md** | [`codex-file-copies-claude-md`](design-codex-file-copies-claude-md.md) |  | 9m<br>7m | heddle, codex |
| B39 |  | **A relaunch record write after two failures drops an ended usage-limit wait** | [`relaunch-record-drops-wait`](design-relaunch-record-drops-wait.md) | T11 | 9m<br>9m | dobby |

## Enhancements (12)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 21h<br>19h | gate, landing |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 2d<br>1m | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  | 22h<br>22h | config, loom, weaver, webster |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  | 6h<br>6h | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 1d<br>22h | webster |
| E8 |  | **Raddle splits a Sketch into too many tasks** | [`raddle-fewer-larger-parts`](design-raddle-fewer-larger-parts.md) |  | 6h<br>6h | stencil, loom |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | T11 | 10m<br>10m | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 10m<br>10m | tools |
| E18 |  | **Landlock area: allow list for per-account Claude config directories** | [`area-claude-account-dirs`](design-area-claude-account-dirs.md) |  | 9m<br>9m | claude, shuttle |
| E19 |  | **Landlock area: per-role rulesets nested in the hub domain** | [`area-per-role-rulesets`](design-area-per-role-rulesets.md) |  | 9m<br>9m | shuttle, reed |
| E20 |  | **Landlock area: refuse a tmux server that runs outside the area's domain** | [`area-refuse-outside-tmux`](design-area-refuse-outside-tmux.md) |  | 9m<br>9m | reed |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) |  | 2m<br>2m | board |

## Features (4)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) | T24 | 6h<br>3h | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) | T24 | 7h<br>3h | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>21h | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 6h<br>6h | fabric, shuttle |
