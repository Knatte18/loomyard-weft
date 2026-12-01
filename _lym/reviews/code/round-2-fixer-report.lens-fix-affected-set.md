```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

**F1: the tests that compare the no-farm reason.** I searched the repo for "no farm is connected". Every assertion on the `DownReason` string still holds against the extended text, because the new text only appends after the unchanged prefix.
- `internal/farmlisten/state_test.go:28` checks the prefix through "shortcut".
- `internal/gatecli/farmrun_integration_linux_test.go:579` uses `HasPrefix` on "no farm is connected".
- `internal/gatecli/farm_test.go:79` and `internal/gatecli/farmroute_integration_linux_test.go:100` check substrings.
- The other hits (`internal/farmlisten/socket_test.go:107` and `:156`, `internal/farmlisten/relay.go:101`, `internal/gatecli/farmroute.go:56`) match different strings, not the `DownReason` text.
- No test compares the whole string.

**F2: callers of `SelfCheck`.** `cmd/lymfarm/main.go:152` is the only caller, and it passes the token. No other code, script or doc uses `selfCheckToken` or the new signature. The `internal/farmserve/doc.go:21` doc line describes `SelfCheck` in prose and names no signature or token, so it is not stale.

Tool calls made:
1. One Bash call, with two greps (the no-farm string, and `SelfCheck`/token/flag usages). My context did not hold the repo-wide caller and assertion sets.
