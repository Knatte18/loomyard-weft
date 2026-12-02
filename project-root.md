# P0 Root: entries under no project

Rendered 2026-12-02 20:33 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **A** · Tasks' account **A**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | **Config modules motif and jacquard replace tapestry and loom.discussion, moved by a cross-module move table** | [`motif-jacquard-config`](design-motif-jacquard-config.md)<br>[Sketch](decision-motif-jacquard-config.md) | jacquard · solid | landing · Finalize | neve | `1` | 7h<br>7h | config, reconcile, loom, profiles, fsutil, batten, board, shed, stencil, shuttle, weaver, docs, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | darn · light | T30 |  | `A` | 1d<br>7h | claude, gate, testkit |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | `A` | 2w<br>2w | shuttle |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Status line records the row name as its kind** | [`status-line-row-kind`](design-status-line-row-kind.md) | `A` | 1h<br>1h | shuttle |
| B3 |  | **Seat death after api-error stall halts as producer-hard-failure, not transient** | [`seat-death-api-error-transient`](design-seat-death-api-error-transient.md) | `A` | 0m<br>0m | shuttle, shed |

## Enhancements (10)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 | `A` | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests drop their hand-written GitHub servers**<br>• intake-agent-guard added trustServer and GET /user to the hand-written GitHub stand-ins; the sweep covers them | [`intake-github-stand-ins`](design-intake-github-stand-ins.md) |  | `A` | 1h<br>15m | board, testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | `A` | 3d<br>3h | weaver |
| E6 |  | **A network-tier test runs the PR-review verb against real GitHub when its code changes**<br>• Finalize runs a real-GitHub end-to-end test of the PR-review verb only when a landing touches its packages | [`prreview-real-github-test`](design-prreview-real-github-test.md) |  | `A` | 2h<br>2h | fabric, shuttle, gate |
| E7 |  | **The dry fast-lane notice names the run going and what waits**<br>• The dry-lane notice reads as an empty lane while a member task runs | [`dry-lane-notice-wording`](design-dry-lane-notice-wording.md) |  | `A` | 1h<br>1h | dobby |
| E8 |  | **intakeagent.Deadline has no caller outside tests**<br>• Upkeep: Deadline is reached by no main | [`dead-intakeagent-deadline`](design-dead-intakeagent-deadline.md) |  | `A` | 53m<br>53m | board, shuttle |
| E9 |  | **intakeagent.Conclude has no caller outside tests**<br>• Upkeep: Conclude is reached by no main | [`dead-intakeagent-conclude`](design-dead-intakeagent-conclude.md) |  | `A` | 53m<br>53m | board, shuttle |
| E10 |  | **intakeagent.takeRecord has no caller outside tests**<br>• Upkeep: takeRecord is reached by no main | [`dead-intakeagent-takerecord`](design-dead-intakeagent-takerecord.md) |  | `A` | 53m<br>53m | board, shuttle |
| E12 |  | **intakeagent.Shuttle.UsageLimitWaitWithin has no caller outside tests**<br>• Upkeep: UsageLimitWaitWithin is reached by no main | [`dead-intakeagent-usagewait`](design-dead-intakeagent-usagewait.md) |  | `A` | 53m<br>53m | board, shuttle |
| E13 |  | **PATTERN-github-auth index line hides that importing internal/pullrequest is guarded** | [`pattern-github-auth-guard-line`](design-pattern-github-auth-guard-line.md) |  | `A` | 0m<br>0m | pattern, landing, git |
