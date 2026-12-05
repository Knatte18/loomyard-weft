# Render the orch role per worktree from its resolved config

An orch read `orch-role.md` (about 44.7 KB) whole at every start and context cycle, and `role-autonomy.md` (about 22.5 KB) beside it at `halts` or `full`.
`RenderRoleFile` rendered both from the embedded bytes, the same for every orch in every hub, so an orch read sections for features its hub has switched off.

Now `RenderRoleFile` takes the orch's `Paths` and renders from what the worktree has active, at every launch and context cycle.
A config change reaches the orch's next read, and a hub with every feature on renders the whole role.

## What changes

- **Request-mail sections move to on-demand files.**
  The decision-record review, the Code-Review round review, the drift judge's rulings and the `[row reached]` brief are now
  `role-record-review.md`, `role-code-review.md`, `role-drift-judge.md` and `role-row-reached.md`.
  The role keeps one pointer line per file, rendered through a marker per `orchengine.RoleRequest`.
  A pointer renders when its key is on in the worktree's resolved config, or when a task's run settings may set the key.
  The key must be settable per task because one run can turn the mail on.
  `orchcli/rolerequests.go` reads the keys: `motif.discussion.review_ask_parent`, `loom.code.review_ask_parent`, `drift.judge_ask_parent` and `loom.notify_parent_on`.
  A key that fails to read counts as on, so a failed read never drops a pointer.
- **The settlement table renders one column.**
  `stopclass.RenderActionsAt` renders the column of the worktree's `beam.autonomy` level and drops rows whose cell there is `lym` or `none`.
  `orchengine.AutonomyTableAt` fills the marker of `role-autonomy.md` with it.
  The full table moved to the new `role-autonomy-levels.md`, for a notice whose `autonomy:` value differs from the worktree's own.
  `RenderActions` and `RenderActionsAt` share a `rowNames` helper.
- **Text cut from the role.**
  Chases keep only what the orch does when one reaches it.
  Releasing notes keeps only what the `board-policy` skill does not say, and points to it.
  The other-hub and other-machine stamps, the triage settings (now in `role-triage.md`) and passing a wish to a parent orch (now in `role-beams.md`) are gone from `orch-role.md`.
  The escalation causes state the record-then-resume steps once.
- **Shared key names.**
  `loomengine.LoomModule`, `driftengine.ConfigModule` and the new `DiscussionReviewAskParentKey`, `CodeReviewAskParentKey` and `NotifyParentOnKey` are exported.
  The parent-seat wiring, the row notice and the role render read the same constants.
- `docs/overview.md` and `pattern/PATTERN-autonomy-table.md` name the two table files and the two renderers.
- Tests cover the render per config, the request keys and `RenderActionsAt`.

## Design decisions

- The mail, not the worktree's config, calls an on-demand file in, because a per-task run setting can turn a mail on for one run.
- Every nil seam on `Paths` reads as today's full role: autonomy `off`, every request on.

## To check by hand

- The aim of about half the bytes an orch on a loomyard-like hub reads at start is not met.
  All four request keys may be set per task, so `roleRequests` renders every pointer on every hub.
  `orch-role.md` fell from 44,672 to 36,786 bytes.
  `role-autonomy.md` fell from 22,472 to 20,649 bytes before its table column and dropped rows.
  Decide whether to accept this or to make further cuts, such as a pointer rendered only for a run that sets the key.
  The check is `internal/orchcli/rolerequests.go`.
- Confirm that no rule an orch must follow was lost from the sections cut from `orch-role.md` and `role-autonomy.md`.

## Merge danger

**Door:** two-way
**Blast radius:** orchrole
