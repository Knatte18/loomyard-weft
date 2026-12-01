```yaml
lens: fix-proposal
outcome: reported
```

No findings.

**F1** (the longer `DownReason` string in `internal/farmlisten/state.go`):
- Every assertion on the no-farm text is a prefix or substring check, and the new text keeps that opening unchanged.
- The assertions are `state_test.go:28`, `farm_test.go:79`, `farmroute_integration_linux_test.go:100` and `farmrun_integration_linux_test.go:579`, plus `socket_test.go:107` and `socket_test.go:156`.
- The `socket_test.go` matches and `farmlisten/relay.go:101` don't read `DownReason` at all. `farmroute.go:56` is a separate message.
- No test compares the whole string.

**F2** (`SelfCheck` now takes a caller token, plus the `-test-self-check-mismatch` flag):
- `callerToken` is cloned before the flip, so the exported `SelfCheckToken` is never mutated.
- The flag is stripped from a clone of `args`, so `serveOptions` never sees it and doesn't exit 2.
- The only production caller of `SelfCheck` is `cmd/lymfarm/main.go`, and it passes the cloned token.
- The red-check failed as intended: with the flip changed to `^= 0x00`, the test saw exit 0 and no handshake line.
- One note, not a finding: `SelfCheckToken` is an exported mutable slice, which the reviewer's fix asked for.

Calls made:
1. `grep` for "no farm is connected", "shortcut starts" and "starts its server" in Go and Markdown files outside `_lym` and `.lym`. My context only had a grep for the first phrase, and the fixer ran tests only in `farmlisten` and `farmserve`, so I needed to see whether any `gatecli` or socket test pinned the old whole string.
