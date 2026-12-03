# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 15:33 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fabric: colleague-branch slug fix, and broad flow tests in fabriccli and pairteardown** | [`fabric-slug-and-broad-tests`](design-fabric-slug-and-broad-tests.md) | darn | Code-Burler-Fix | neve | `A [1]` | 2h<br>1h | fabric, testkit |
| T9 | **Reed: autonomy button, and broad flow tests in reedengine and reedcli** | [`reed-button-and-broad-tests`](design-reed-button-and-broad-tests.md) | darn | Code-Burler-Review | neve | `A [1]` | 3h<br>1h | reed, config, testkit |
| T18 | **Fixes: gate test in a plain worktree, slow report landed, drift judge guard, lost local config overrides** | [`gate-report-drift-config-fixes`](design-gate-report-drift-config-fixes.md) | darn | Code-Burler-Fix | neve | `A [1]` | 1h<br>1h | gate, report, drift, config |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Tier0 table tests for the landing batch take and bisect rules**<br>• The landing batch take and bisect rules have no tier0 table tests; the judge rule is built | [`landingshed-batch-rule-tests`](design-landingshed-batch-rule-tests.md) | darn |  | 3 |  | 1h<br>1m | landing |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Digest: merged notes join their task, gone entries show no reused handle**<br>• The hub-event digest groups a merged note under its task and heads a gone entry by slug | [`digest-merge-and-gone-handles`](design-digest-merge-and-gone-handles.md) | darn | T3<br>T18 |  |  | 19m<br>1m | report |
| T8 | **Farm tests: event waits for the flaky farmserve test, settable waits for gatecli farm flows**<br>• farmserve and gatecli farm tests wait on events or short settable waits, not fixed durations | [`farm-test-waits`](design-farm-test-waits.md) | darn | T17 |  |  | 1h<br>1m | farm, gate, testkit |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) |  | 3h<br>1h | dobby, fabric |
