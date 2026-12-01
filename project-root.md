# P0 Root: entries under no project

Rendered 2026-12-01 19:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **6** · Account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve |  | 1d<br>1d |  |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing pusher stops on a pruned run and leaves main unpushed**<br>• A stale ledger landing whose board entry was pruned fails DoneWrite and blocks every later push of main. | [`land-pusher-skips-main`](design-land-pusher-skips-main.md) | darn |  | 1 |  | 29m<br>3m | landing, deploy |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  |  | 1d<br>11h | loom, dobby, batten, tender |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1d<br>2h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (9)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 1d<br>10h | testkit |
| B2 |  | **The arbiter and the orch both settle one Code-Review stop** | [`arbiter-orch-in-scope-race`](design-arbiter-orch-in-scope-race.md) |  | 1h<br>1h | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 1d<br>1d | loom |
| B8 |  | **The farm connection silence bound may drop a loaded farm and send calls local** | [`farm-silence-drops-loaded-farm`](design-farm-silence-drops-loaded-farm.md) |  | 5h<br>5h | gate |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) |  | 1d<br>1d | shuttle, pattern |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) |  | 1d<br>4h | termwindow, desktop |
| B19 |  | **Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit** | [`gate-fixer-overlaps-writer`](design-gate-fixer-overlaps-writer.md) |  | 10h<br>10h | darn, shuttle, loom |
| B34 |  | **heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md** | [`codex-file-copies-claude-md`](design-codex-file-copies-claude-md.md) |  | 4h<br>4h | heddle, codex |
| B39 |  | **A relaunch record write after two failures drops an ended usage-limit wait** | [`relaunch-record-drops-wait`](design-relaunch-record-drops-wait.md) |  | 4h<br>4h | dobby |

## Enhancements (15)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 3h<br>3h | testkit |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  |  | 1d<br>1d | gate, landing |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 2d<br>4h | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  |  | 1d<br>1d | config, loom, weaver, webster |
| E5 |  | **Pick an auto account per fresh session, paced over its five-hour window** | [`account-five-hour-pacing`](design-account-five-hour-pacing.md) | T23 |  | 1h<br>1h | claude, dobby |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  |  | 11h<br>11h | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  |  | 1d<br>1d | webster |
| E8 |  | **Raddle splits a Sketch into too many tasks** | [`raddle-fewer-larger-parts`](design-raddle-fewer-larger-parts.md) |  |  | 11h<br>11h | stencil, loom |
| E9 |  | **Let a config reinterpretation move a whole-entry pin forward to a new default** | [`reinterpret-forward-to-default`](design-reinterpret-forward-to-default.md) |  |  | 1h<br>1h | docs, config, pattern |
| E10 | L | **Report landed runs no gate verified** | [`unverified-completion-rate`](design-unverified-completion-rate.md) |  |  | 3h<br>3h | report, gate |
| E12 |  | **The board always shows the account a running task uses** | [`board-shows-picked-account`](design-board-shows-picked-account.md) |  |  | 1h<br>1h | board, claude |
| E15 |  | **areaengine.Scope is reached by no main package**<br>• Upkeep test flags internal/areaengine.Scope as dead production code | [`areaengine-scope-unreached`](design-areaengine-scope-unreached.md) |  |  | 28m<br>28m | creel, cwd |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  |  | 4h<br>4h | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  |  | 4h<br>4h | tools |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) |  |  | 4h<br>4h | board |

## Features (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) |  | 11h<br>7h | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) |  | 12h<br>7h | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>1d | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 10h<br>10h | fabric, shuttle |
