# Gate fix reply

Fixed both failures; none left.
`lym gate test --gate darn-write` passes after the fixes, and the worktree is clean.

- **Over-long comment line** (`internal/beamcli/dobbyintake_integration_test.go`, the doc comment of `TestHubIntakeDeps_ReadsTheBoard`): split into two sentences, one per line (commit `685e69e4f`).
- **`TestHubIntakeDeps_ReadsTheBoard` failed on `Notes()`** (found by the gate re-run, since the first run stopped before any test): the fixture wrote the `on-bug` note's `beam.autonomy` as the string `"true"`.
  The key takes a YAML boolean or the text `full`, so the value read as refused.
  The fixture now writes the boolean `true`; the expected notes are unchanged (commit `7fe4dccee`).
