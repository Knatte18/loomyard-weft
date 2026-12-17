Fixed both listed failures, in one `fix:` commit.

- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
  moved the `labels`, `profiles` and `entry-types` verbs from `internal/boardcli/cli.go` to `internal/boardcli/picklists.go`,
  and lowered the `cli.go` ratchet entry to its new count, 1455.
  Cut one line from the `UpsertPayloadKeys` comment in `internal/boardengine/store.go`, back to 1148.
- `TestCLIForm_EveryCommand`:
  folded the `motif_reason` line of the `upsert` help into the `parked`/`triage_skip` line.
  The help no longer says that a run's agent may not set it; the refusal message and the `boardcli` package doc still do.

No check was loosened.
`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` pass.
