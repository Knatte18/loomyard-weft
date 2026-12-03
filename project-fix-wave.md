# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 13:42 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Batten notice holds for a starting arbiter, and arbiter marker writes and shuttle start returns are logged** | [`batten-notice-strandless-arbiter`](design-batten-notice-strandless-arbiter.md) | darn | starting · Worktree-Create | neve |  | 1h<br>2m | batten, arbiter, shuttle |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | landing · Finalize | neve | `B [2]` | 3d<br>1d | fabric, batten, dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Shuttle: stop typing /color, and the rm guard judges only the rm arguments** | [`drop-session-color`](design-drop-session-color.md) | darn |  | 1 |  | 1h<br>2m | shuttle, orch |

## Layer A (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) | darn | T10 |  |  | 1h<br>3m | dobby, fabric |
| T7 | **Fabric: colleague-branch slug fix, and broad flow tests in fabriccli and pairteardown** | [`fabric-slug-and-broad-tests`](design-fabric-slug-and-broad-tests.md) | darn | T25<br>T2<br>T4 |  |  | 35m<br>2m | fabric, testkit |
| T8 | **Instructions: under full autonomy the orch releases bug fixes itself; timed gate calls pin a host** | [`full-auto-orch-releases`](design-full-auto-orch-releases.md) | darn | T10 |  |  | 1h<br>2m | orch, dobby, board, stencil |
| T9 | **Reed: autonomy button, and broad flow tests in reedengine and reedcli** | [`reed-button-and-broad-tests`](design-reed-button-and-broad-tests.md) | darn | T2<br>T4 |  |  | 1h<br>2m | reed, config, testkit |
| T18 | **Fixes: gate test in a plain worktree, slow report landed, drift judge guard, lost local config overrides** | [`gate-report-drift-config-fixes`](design-gate-report-drift-config-fixes.md) | darn | T2<br>T11<br>T10 |  |  | 3m<br>2m | gate, report, drift, config |
