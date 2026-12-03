# P0 Root: entries under no project

Rendered 2026-12-03 10:14 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Research index and reports state what came of each study**<br>• Each study shows the change it led to, so an outside reader does not take a fixed finding as a current weakness | [`research-index-outcomes`](design-research-index-outcomes.md) | darn · docs | landing · Finalize | neve | `A [1]` | 13m<br>13m | docs |

## Research (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Study: halts per landed run on the current build**<br>• Repeat the 2026-11-27 stop-class count on runs landed since the fixes | [`stop-classes-remeasure`](design-stop-classes-remeasure.md) |  | 42m<br>42m | batten, arbiter |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 11m<br>11m | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **lym orch stop keeps the orch run directory until its resume** | [`orch-stop-keeps-run-dir`](design-orch-stop-keeps-run-dir.md) |  | 2h<br>2h | orch, shuttle |
| B2 |  | **Claude subagent worktrees dirty the prime and look like orphan pairs**<br>• Agent-tool isolation worktrees under .claude/worktrees block Land deploy and trip the dobby orphan scan | [`claude-agent-worktrees`](design-claude-agent-worktrees.md) |  | 1h<br>29m | dobby, fabric |
| B3 |  | **A new beam may freeze the prime task account**<br>• lym beam create may copy task_account, so the beam stops following account set in the prime | [`beam-create-task-account`](design-beam-create-task-account.md) |  | 29m<br>29m | config, workspaces |

## Enhancements (6)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 2h<br>1h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 1h<br>1h | claude |
| E4 |  | **Timing report splits review out of the implementer phase**<br>• lym report timing counts review, description and waiting batches as implementer time | [`timing-report-implementer-split`](design-timing-report-implementer-split.md) |  |  | 1h<br>1h | report |
| E5 |  | **Remove the uncalled fabricengine createArchiveTag** | [`dead-createarchivetag`](design-dead-createarchivetag.md) |  |  | 1h<br>1h | fabric |
| E6 |  | **Cap production file length with a ratchet and split the longest files**<br>• 41 production files pass 1000 lines; a pattern check stops growth and the longest are split | [`production-file-size-cap`](design-production-file-size-cap.md) |  |  | 42m<br>42m | pattern |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 2h<br>2h | claude, shuttle |
