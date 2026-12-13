All reported failures are fixed and committed.
`lym gate test --gate darn-write` then passed with 0 failures.

- `TestCLITree_EveryCommand/reed/bare` and `/reed/bogus`: the reed pre-run skipped `attach` where it should skip the `reed` group command, so the group command now skips again (`internal/reedcli/cli.go`).
- `TestCommand_AttachAndUp_RefuseFabricCheckouts/AttachInBolt`: same cause; `attach` skipped the pre-run and dereferenced a nil engine.
  It resolves its location again.
- `TestWire_EverySeamFilled`: `Land.RecordAreaDeploy` no longer exists, so its stale `intentionallyNil` entry is removed (`internal/loomcli/wiring_seams_test.go`).

Nothing was left unfixed.
