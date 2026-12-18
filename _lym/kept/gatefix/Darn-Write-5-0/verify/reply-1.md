Both listed failures are fixed and committed.

- `TestPayloadUse_MatchesDeclaredKeys/every_payload_command_has_a_row`: `board triage start` now declares its payload keys (`triageStartPayload`) and has a row in the test.
  The verb checks the payload against that declaration, so an unknown top-level key is refused as `unknown field: "<key>"`, as the other board verbs word it.
- `TestTriageAgent/AnOlderBuildsRecords/AnAgentTheStateRecordKeepsIsConcludedFromThatEntry`: the fault was in the test's setup.
  Its board held no note, so the triage step dropped `alpha` from the seen set in the same tick that concluded the agent.
  The note now stays on the board for that row. No assertion changed.

`lym gate test --gate darn-write` passed (tier1: 5051 passed, 0 failed, 1 skipped; vet and guard passed).
`lym loom lint-comments` from the report's base passed, and the worktree is clean.
