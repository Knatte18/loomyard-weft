All three reported failures are fixed in one `fix:` commit; nothing was left.

- `TestPeerVerbs/.../NoTerminalAndNoHubsOrSlots` and `.../NoTerminalAndNoSlots` (`internal/peercli/cli_test.go`): the output is JSON, which escapes `<` and `>`, so the expected strings now use the escaped placeholders. They assert the same refusal text.
- `TestCLITree_EveryCommand/root.Long_names_every_mounted_module`: added `version` to the module list in `cmd/lym/main.go`.

`lym gate test ./internal/peercli ./cmd/lym` and `lym gate test --gate darn-write` both ran with no failures. In the latter, tier1 had no verdict on the farm and passed on its local rerun.
