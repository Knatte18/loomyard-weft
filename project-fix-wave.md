# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 14:47 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) | darn | Code-Burler-Fix | neve | `A [1]` | 2h<br>1h | dobby, fabric |
| T7 | **Fabric: colleague-branch slug fix, and broad flow tests in fabriccli and pairteardown** | [`fabric-slug-and-broad-tests`](design-fabric-slug-and-broad-tests.md) | darn | starting · Worktree-Create | neve |  | 1h<br>1h | fabric, testkit |
| T8 | **Instructions: under full autonomy the orch releases bug fixes itself; timed gate calls pin a host** | [`full-auto-orch-releases`](design-full-auto-orch-releases.md) | darn | landing · Finalize | neve | `A [1]` | 2h<br>1h | orch, dobby, board, stencil |
| T12 | **Shuttle: stop typing /color, and the rm guard judges only the rm arguments** | [`drop-session-color`](design-drop-session-color.md) | darn | landing · Finalize | neve | `B [2]` | 2h<br>1h | shuttle, orch |
| T18 | **Fixes: gate test in a plain worktree, slow report landed, drift judge guard, lost local config overrides** | [`gate-report-drift-config-fixes`](design-gate-report-drift-config-fixes.md) | darn | Darn-Write | neve | `B [2]` | 1h<br>1h | gate, report, drift, config |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Reed: autonomy button, and broad flow tests in reedengine and reedcli** | [`reed-button-and-broad-tests`](design-reed-button-and-broad-tests.md) | darn |  | 1 |  | 2h<br>1h | reed, config, testkit |
