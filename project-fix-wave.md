# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 13:37 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | landing · Finalize | neve | `B [2]` | 3d<br>1d | fabric, batten, dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Batten notice hold misses an arbiter still starting** | [`batten-notice-strandless-arbiter`](design-batten-notice-strandless-arbiter.md) | darn |  | 2 |  | 1h<br>0m | batten, arbiter |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) | darn | T10 |  |  | 1h<br>0m | dobby, fabric |

## Draft (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Pair removal mistakes a colleague branch ending in the slug for the pair own**<br>• inspectPair should tell a colleague branch knut/<slug> from the pair warp branch | [`fabric-colleague-branch-slug`](design-fabric-colleague-branch-slug.md) | darn | T25 |  |  | 31m<br>0m | fabric |
| T8 | `draft` **Under full autonomy the orch triages and releases bug fixes itself** | [`full-auto-orch-releases`](design-full-auto-orch-releases.md) | darn | T10 |  |  | 1h<br>0m | orch, dobby, board |
| T9 | `draft` **Reed status line button that sets the autonomy level** | [`reed-autonomy-button`](design-reed-autonomy-button.md) | darn |  |  |  | 1h<br>0m | reed, config |
| T12 | `draft` **lym stops typing /color into the sessions it starts** | [`drop-session-color`](design-drop-session-color.md) | darn |  |  |  | 56m<br>0m | shuttle, orch |
