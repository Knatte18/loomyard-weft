# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 10:55 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Drift-Verify judge guard blames lym's own ask records on the judge session** | [`drift-judge-guard-asks`](design-drift-judge-guard-asks.md) | darn | Code-Burler-Review | neve | `A [1]` | 20m<br>10m | drift, arbiter |
| T5 | **Claude subagent worktrees dirty the prime and look like orphan pairs**<br>• Agent-tool isolation worktrees under .claude/worktrees block Land deploy and trip the dobby orphan scan | [`claude-agent-worktrees`](design-claude-agent-worktrees.md) | darn | Code-Burler-Review | neve | `A [1]` | 2h<br>10m | dobby, claude |
| T6 | **lym orch stop keeps the orch run directory until its resume** | [`orch-stop-keeps-run-dir`](design-orch-stop-keeps-run-dir.md) | darn | Darn-Write | neve | `A [1]` | 3h<br>10m | orch, shuttle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A new beam may freeze the prime task account**<br>• lym beam create may copy task_account, so the beam stops following account set in the prime | [`beam-create-task-account`](design-beam-create-task-account.md) | darn |  | 1 |  | 1h<br>10m | config, workspaces |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 2d<br>1d | fabric, batten, dobby |
