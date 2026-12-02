# P0 Root: entries under no project

Rendered 2026-12-02 09:34 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **3** · Account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve |  | 2d<br>2d |  |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  |  | 1d<br>1d | loom, dobby, batten, tender |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (14)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 1d<br>1d | testkit |
| B2 |  | **The arbiter and the orch both settle one Code-Review stop** | [`arbiter-orch-in-scope-race`](design-arbiter-orch-in-scope-race.md) |  | 15h<br>15h | loom |
| B3 |  | **Account choice forecasts use and paces sessions to fill each window by its reset**<br>• Replace hard window thresholds with a forecast from measured use per session, pacing sessions so each five-hour window ends near 80-90% at its reset | [`account-threshold-spreads-load`](design-account-threshold-spreads-load.md) |  | 13h<br>1h | claude |
| B4 |  | **An orch session runs on the account lym picks for its prime or beam**<br>• Orch launches and relaunches export CLAUDE_CONFIG_DIR from beam.account, and a verb moves a running orch to another account | [`orch-follows-beam-account`](design-orch-follows-beam-account.md) |  | 2h<br>2h | claude, orch, batten |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 1d<br>1d | loom |
| B6 |  | **A hub config reconcile by a newer build fails an older build's running gate test and halts Finalize** | [`old-build-reads-new-config`](design-old-build-reads-new-config.md) |  | 0m<br>0m | config, gate, reconcile |
| B7 |  | **Finalize halt names a stale verify log when the landing failure record cannot be rewritten** | [`finalize-halt-stale-log`](design-finalize-halt-stale-log.md) |  | 0m<br>0m | landing, gate |
| B8 |  | **A beam sets its orch's account and its tasks' account apart, both inherited**<br>• Two account settings per beam or project: its own orch session and the tasks under it, each inherited downward | [`task-account-not-inherited`](design-task-account-not-inherited.md) |  | 1h<br>1h | claude, config, batten |
| B9 |  | **Land pushes the landed tip to origin before its deploy**<br>• Land deployed before the landing pusher had pushed main, and halted; it should push now and wait for origin first | [`land-deploy-waits-for-push`](design-land-deploy-waits-for-push.md) |  | 35m<br>35m | batten, landing, deploy |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) |  | 1d<br>1d | shuttle, pattern |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) |  | 1d<br>18h | termwindow, desktop |
| B19 |  | **Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit** | [`gate-fixer-overlaps-writer`](design-gate-fixer-overlaps-writer.md) |  | 1d<br>1d | darn, shuttle, loom |
| B34 |  | **heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md** | [`codex-file-copies-claude-md`](design-codex-file-copies-claude-md.md) |  | 18h<br>18h | heddle, codex |
| B39 |  | **A relaunch record write after two failures drops an ended usage-limit wait** | [`relaunch-record-drops-wait`](design-relaunch-record-drops-wait.md) |  | 18h<br>18h | dobby |

## Enhancements (16)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 16h<br>16h | testkit |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  |  | 1d<br>1d | gate, landing |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>18h | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  |  | 1d<br>1d | config, loom, weaver, webster |
| E5 |  | **Pick an auto account per fresh session, paced over its five-hour window** | [`account-five-hour-pacing`](design-account-five-hour-pacing.md) |  |  | 15h<br>15h | claude, dobby |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  |  | 1d<br>1d | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  |  | 1d<br>1d | webster |
| E8 |  | **Raddle splits a Sketch into too many tasks** | [`raddle-fewer-larger-parts`](design-raddle-fewer-larger-parts.md) |  |  | 1d<br>1d | stencil, loom |
| E9 |  | **Let a config reinterpretation move a whole-entry pin forward to a new default** | [`reinterpret-forward-to-default`](design-reinterpret-forward-to-default.md) |  |  | 15h<br>15h | docs, config, pattern |
| E10 | L | **Report landed runs no gate verified** | [`unverified-completion-rate`](design-unverified-completion-rate.md) |  |  | 16h<br>16h | report, gate |
| E12 |  | **The board always shows the account a running task uses** | [`board-shows-picked-account`](design-board-shows-picked-account.md) |  |  | 15h<br>15h | board, claude |
| E13 |  | **Review lenses stop asking for a test row per branch** | [`lenses-broad-tests`](design-lenses-broad-tests.md) |  |  | 2h<br>2h | lenses |
| E14 |  | **lym runs only on named, numbered Claude accounts and logs each in with one verb**<br>• Drop the default login from lym, name accounts per hub and map names to machine account numbers, and add lym claude login | [`claude-accounts-named-no-default`](design-claude-accounts-named-no-default.md) |  |  | 2h<br>59m | claude, config, desktop |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  |  | 18h<br>18h | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  |  | 18h<br>18h | tools |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) |  |  | 18h<br>18h | board |

## Features (6)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) |  | 1d<br>21h | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) |  | 1d<br>1h | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>1d | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 1d<br>1d | fabric, shuttle |
| F6 |  | **Heddle renders skills such as board-policy, with repository rules beside lym defaults**<br>• Move board-policy into heddle as a rendered skill so a hub keeps its own board rules, the motif rule first | [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md) |  | 8m<br>8m | heddle, orch, board |
| F7 |  | **Projects carry a lane, and the dobby keeps a fast-lane project running**<br>• A project lane field such as fast makes the dobby keep one run going per fast-lane project and tell the orch when one runs dry | [`project-lanes`](design-project-lanes.md) |  | 3m<br>3m | board, dobby |
