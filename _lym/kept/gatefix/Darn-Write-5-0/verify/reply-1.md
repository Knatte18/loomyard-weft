Fixed both failures; `lym gate test --gate darn-write` now passes tier1 and guard tier0.

- `TestProducers_CodexManifestHoldsClaudes` and `TestSeats_CodexManifestHoldsClaudes` rejected the bare skill name `board-policy`, which the triage, board-tidy and raddle roles now load.
  `addSkills` in `internal/shuttleparity/seats_test.go` now writes a name with no colon as a project skill under the worktree's `.claude/skills/<name>/SKILL.md`.
  Both engines resolve a bare name there, so the comparison still covers it.
  The `<plugin>:<name>` path is unchanged, and no assertion was loosened.

Left: none.
