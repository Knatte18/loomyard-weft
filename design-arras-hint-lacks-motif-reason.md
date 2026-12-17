# Arras release refusal names a motif upsert the motif rule refuses

`arras-hint-lacks-motif-reason` · Task · bug, board · draft

Depends on: [`autonomy-two-levels`](design-autonomy-two-levels.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`intake-trusted-logins`](design-intake-trusted-logins.md)

Seen in the entry-type-rule-set landing (f3a30d6b2), under To check by hand, and in the board tidy of 2026-12-17.

`checkArrasReleases` in `internal/boardengine/arrasrelease.go` names `lym board upsert` with `"recipe":"motif"` as the way forward.
The motif rule now refuses that upsert on a `bug` or `enhancement` task that carries no `motif_reason`, so the named step fails.

Idea: the way forward names `motif_reason` when the task's type needs one, or names darn as the route for a bug or light enhancement, as `lym board entry-types` gives it.