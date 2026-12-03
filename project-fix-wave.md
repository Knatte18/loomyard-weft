# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 12:25 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Arbiter circling verbs are refused: no attempt holds the stop**<br>• 4 of 13 arbiter attempts in 40 landed runs had their verb refused and handed the escalation on | [`arbiter-verbs-refused-no-hold`](design-arbiter-verbs-refused-no-hold.md) | darn | Friction-Reflect | neve | `B [2]` | 1h<br>36m | arbiter, loom |
| T4 | **Batten Run-Shed fails while its inner run lives on** | [`batten-shed-spawn-false-fail`](design-batten-shed-spawn-false-fail.md) | darn | Code-Bouncer | neve | `B [2]` | 57m<br>36m | batten, loom |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>1d | fabric, batten, dobby |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **Account show prints a stale blocked-until time** | [`account-blocked-until-stale`](design-account-blocked-until-stale.md) |  | 1h<br>36m | claude |
