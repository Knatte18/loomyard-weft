# P0 Root: entries under no project

Rendered 2026-12-02 20:03 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | **Config modules motif and jacquard replace tapestry and loom.discussion, moved by a cross-module move table** | [`motif-jacquard-config`](design-motif-jacquard-config.md)<br>[Sketch](decision-motif-jacquard-config.md) | jacquard · solid | Weave · Weaver | neve | `1` | 6h<br>6h | config, reconcile, loom, profiles, fsutil, batten, board, shed, stencil, shuttle, weaver, docs, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | darn · light | T30 |  | `auto` | 1d<br>6h | claude, gate, testkit |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | `auto` | 2w<br>2w | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Status line records the row name as its kind** | [`status-line-row-kind`](design-status-line-row-kind.md) | `auto` | 33m<br>33m | shuttle |

## Enhancements (9)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 | `auto` | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests drop their hand-written GitHub servers**<br>• intake-agent-guard added trustServer and GET /user to the hand-written GitHub stand-ins; the sweep covers them | [`intake-github-stand-ins`](design-intake-github-stand-ins.md) |  | `auto` | 36m<br>36m | board, testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | `auto` | 3d<br>3h | weaver |
| E6 |  | **A network-tier test runs the PR-review verb against real GitHub when its code changes**<br>• Finalize runs a real-GitHub end-to-end test of the PR-review verb only when a landing touches its packages | [`prreview-real-github-test`](design-prreview-real-github-test.md) |  | `auto` | 2h<br>1h | fabric, shuttle, gate |
| E7 |  | **The dry fast-lane notice names the run going and what waits**<br>• The dry-lane notice reads as an empty lane while a member task runs | [`dry-lane-notice-wording`](design-dry-lane-notice-wording.md) |  | `auto` | 1h<br>1h | dobby |
| E8 |  | **intakeagent.Deadline has no caller outside tests**<br>• Upkeep: Deadline is reached by no main | [`dead-intakeagent-deadline`](design-dead-intakeagent-deadline.md) | T5 | `auto` | 23m<br>23m | board, shuttle |
| E9 |  | **intakeagent.Conclude has no caller outside tests**<br>• Upkeep: Conclude is reached by no main | [`dead-intakeagent-conclude`](design-dead-intakeagent-conclude.md) | T5 | `auto` | 23m<br>23m | board, shuttle |
| E10 |  | **intakeagent.takeRecord has no caller outside tests**<br>• Upkeep: takeRecord is reached by no main | [`dead-intakeagent-takerecord`](design-dead-intakeagent-takerecord.md) | T5 | `auto` | 23m<br>23m | board, shuttle |
| E12 |  | **intakeagent.Shuttle.UsageLimitWaitWithin has no caller outside tests**<br>• Upkeep: UsageLimitWaitWithin is reached by no main | [`dead-intakeagent-usagewait`](design-dead-intakeagent-usagewait.md) | T5 | `auto` | 23m<br>23m | board, shuttle |
