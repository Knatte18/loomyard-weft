# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 11:22 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A new beam may freeze the prime task account**<br>• lym beam create may copy task_account, so the beam stops following account set in the prime | [`beam-create-task-account`](design-beam-create-task-account.md) | darn | Code-Burler-Review | neve | `A [1]` | 1h<br>37m | config, workspaces |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 2d<br>1d | fabric, batten, dobby |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **lym orch stop keeps the orch run directory until its resume** | [`orch-stop-keeps-run-dir`](design-orch-stop-keeps-run-dir.md) |  | 3h<br>37m | orch, shuttle |
