# P0 Root: entries under no project

Rendered 2026-12-02 11:34 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **3** · Account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Rename the implementer row Webster to Weave, showing the implementer beside it**<br>• The row shows Webster while Weaver runs it; the shared row name Weave, the implementer shown beside it | [`implement-row-name`](design-implement-row-name.md) | darn | Darn-Write | neve |  | 1h<br>1h | shed, loom, webster, weaver |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  |  | 1d<br>1d | loom, dobby, batten, tender |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 2d<br>1d | testkit |

## Enhancements (13)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 18h<br>18h | testkit |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  |  | 1d<br>1d | gate, landing |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>20h | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  |  | 1d<br>1d | config, loom, weaver, webster |
| E5 |  | **Overview shows the implementer row's batches: cards, done, time, left**<br>• The overview shows each batch of Webster or Weaver with its cards, state, duration and how many remain | [`implementer-batch-progress`](design-implementer-batch-progress.md) |  |  | 1h<br>1h | webster, weaver, cli |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  |  | 1d<br>1d | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  |  | 2d<br>1d | webster |
| E8 |  | **Raddle turns an open risk on an unlanded task into a dependency, and drops risks whose tasks landed**<br>• Raddle sets depends_on from open risks naming unlanded tasks and treats risks on landed tasks as settled | [`raddle-risks-to-deps`](design-raddle-risks-to-deps.md) |  |  | 19m<br>19m | loom, stencil |
| E9 |  | **Raddle gives a darn part from a Sketch light, and solid only when it risks data**<br>• Narrow raddle's solid exception for darn parts to data risk, since the Sketch already reviewed the design | [`raddle-sketch-darn-light`](design-raddle-sketch-darn-light.md) |  |  | 5m<br>5m | stencil, loom, profiles |
| E10 | L | **Report landed runs no gate verified** | [`unverified-completion-rate`](design-unverified-completion-rate.md) |  |  | 18h<br>1h | report, gate |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  |  | 20h<br>20h | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  |  | 20h<br>20h | tools |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) |  |  | 20h<br>20h | board |

## Features (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) |  | 1d<br>23h | claude |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>1d | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 1d<br>1d | fabric, shuttle |
| F6 |  | **Heddle renders skills such as board-policy, with repository rules beside lym defaults**<br>• Move board-policy into heddle as a rendered skill so a hub keeps its own board rules, the motif rule first | [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md) |  | 2h<br>2h | heddle, orch, board |
| F7 |  | **Projects carry a lane, and the dobby keeps a fast-lane project running**<br>• A project lane field such as fast makes the dobby keep one run going per fast-lane project and tell the orch when one runs dry | [`project-lanes`](design-project-lanes.md) |  | 2h<br>2h | board, dobby |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) |  | 2d<br>2d |  |
