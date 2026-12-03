Fixed all four comment-format failures in `internal/loomcli`, committed as `fix: break comments at sentence boundaries in loomcli tests`:

- `projectrecord_integration_test.go`: the `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit` doc comment and the `requireProjectRecordCommitted` doc comment now break at sentence boundaries.
- `runshub_helper_test.go`: the file header is shortened below 120 characters, and the `newRunsFixture` doc comment now breaks at a sentence boundary.

`lym gate test --gate darn-write` ran after the fix: tier1 passed (2305 passed, 0 failed, 13 skipped) and the tier0 guard passed (168 passed, 0 failed).
No failure was left.
