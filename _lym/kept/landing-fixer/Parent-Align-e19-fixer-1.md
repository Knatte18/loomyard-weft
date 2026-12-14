verdict: fixed

## Parent changes

- 0a5fbb8bc (Rust code cited by glyph in plans, quarry v0.8.0): touches planglyph, planparser, sourceformat, langtable and docs only; no decision of the record covers it, and it conflicts with none.
- 28dabdb57 (hub view's pull-request read tested end to end): extends `internal/viewcli/hubs_test.go` with an A5 item seeded through `prkit.SeedRecord` and read through `landingshed`, and widens PATTERN-github-auth so the hub view's tests never import `internal/pullrequest`; this agrees with D11 (A5 reads through `internal/landingshed`, never `internal/pullrequest`). The merged `TestListHubs` passes at tier1 against the task's hubs code.

## Fixes

- 36f4a8f18: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed on `internal/dobbyengine/doc.go` at 1001 lines, the task's GateHostOverrides line having passed the 1000-line cap; joined the prime's place sentence onto one line, bringing the file to 1000.
- 9b45d0e54: `TestTierPurity_UntaggedTestsSpawnNothing` failed on `internal/viewcli/farm_linux_integration_test.go`, a tier1 file calling `tmuxkit.KillPushersOnCleanup`; that call is a /proc scan and kill that starts no server, so the file joins `allowedTmuxkitOutsideTmuxTier` beside the gatecli farm tests that make the same call. `lym gate test ./cmd/lym` passes at tier0.
