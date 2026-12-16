Fixed `cmd/lym.TestCLIForm_EveryCommand`: the `Long` of `lym fabric cleanup` was over its byte cap.
The paragraph on pushing local `archive/<slug>/*` tags before a remote delete moved from the help text to the Cleanup section of `internal/fabriccli/doc.go`.

`lym gate test --gate darn-write` passes and `lym loom lint-comments` is clean. No failure is left.
