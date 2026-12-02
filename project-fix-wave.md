# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-02 12:55 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 21h · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Land pushes before its deploy, and a Finalize halt names the log of the failure it judged** | [`landing-halt-fixes`](design-landing-halt-fixes.md) | darn | starting · Worktree-Create | neve |  | 3h<br>47m | batten, landing, deploy, gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **One settler per Code-Review stop, and gate and fixer wait for the writer's recorded decision** | [`loom-stop-races`](design-loom-stop-races.md) | darn |  | 1 |  | 1d<br>47m | loom, darn, shuttle |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A running older build survives a newer build's config, and reinterpretation can move a pin to a new default** | [`config-version-skew`](design-config-version-skew.md) | darn | T10 |  |  | 18h<br>47m | config, gate, reconcile, docs, pattern |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 2d<br>5h | fabric, batten, dobby |
