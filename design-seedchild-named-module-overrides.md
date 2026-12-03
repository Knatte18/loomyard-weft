# Seed-Child still replaces local overrides of modules the run settings name

`seedchild-named-module-overrides` · Note · bug, batten, config

Depends on: [`gate-report-drift-config-fixes`](design-gate-report-drift-config-fixes.md)

## Seen (2026-12-03, gate-report-drift-config-fixes Code-Bouncer round 2, finding F1, accepted at the hard cap)

Issue #378 asks that worktree creation never remove a local override written after the worktree appears.
gate-report-drift-config-fixes made Seed-Child's `writeRunSettings` remove only local files an earlier call recorded writing.
It still replaces the whole `<module>.local.yaml` of every module the prepared run settings name, through `WriteLocalOverride`.
Every profile in `internal/runprofile/template.yaml` names loom for every recipe,
so a `lym config loom --layer local` override set while the run starts is always lost,
and a beam or drift override is lost whenever the task's run settings name that module.
`internal/battenshed/doc.go` and `deps.go` still say such a hand edit is lost.

## Fix

Make `lym config <module> --layer local --set` refuse in a task worktree whose run has not passed Seed-Child,
with a refusal that names the row and says to retry once it is Done.
Update the Seed-Child paragraph in `internal/battenshed/doc.go` and the `RemoveLocalOverrides` comment in `deps.go` to match.
