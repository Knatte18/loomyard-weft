```yaml
lens: fix-claims
outcome: reported
```

Checked the claims the fix added to the decision record and support log against the code at HEAD.

**LOW — D3, the `internal/slackengine` Move bullet, "the retry cap and hold over attempts and times inside `inbound.retryOrGiveUp`"**
- **Problem:** the claim that the retry cap sits in `inbound.retryOrGiveUp` is not supported by its body.
- **Evidence:** `internal/slackengine/inbound.go:837` opens `retryOrGiveUp`, and the next function's doc comment (`// answer posts text to the channel, escaped.`) starts about 21 lines later. In that span, no line holds "cap", "max" or "attempt". The cap or attempt count may sit in a caller or in a field the function reads, but the bullet names this function as its site.
- **Fix:** name the function that holds the attempt cap, or drop the function name and keep the family only.

Claims I checked that hold:
- **F3, `boardtest`:** its only builder call site is `hubforge.CopyHub` at `boardtest/sync_test.go:31`. The other builder-package call is the exempt `gitkit.HermeticGitEnv` at `testmain_test.go:18`.
- **Scope, file-length:** `fileLengthCap = 1000` is at `cmd/lym/filelength_test.go:19`, and `pattern/PATTERN-file-length.md` exists.
- **F8, D7:** `fabricengine.NewBolt` is called in boardengine tests, in `boltreplay_integration_test.go` and `endedset_integration_test.go`.
- **F12, D8:** a `package_costs` `latest` row carries `host` and `measured`. The keys of one row are git_calls, host, kernel, measured, processes, sleep_seconds, system_seconds, tmux_servers and user_seconds.
- **F5 and F13, board entry:** "Discussion may conclude that a package needs no rule move and only a fold" is word for word on line 24 of the entry body. Line 20 says "Move each such rule into a pure function, in the package or a core package beside it, with a table test", which backs D1's claim.
- **Taken from my context:** the `creelcli` test files are all `package creelcli`, and the daemon-log subtest uses `t.TempDir()`. The `WriteHold` judgement is at `holdwrite.go:66-80`, and the `SetOwners` and `commitBoardWriteAndPush` skip branches are at `ownerset.go:190` and `registrysetter.go:177`. `TestApplySkipEnv` exists, and `TestFabricReplay` is tier0.

Throwaway repositories created: none.

Tool calls:
1. Grepped `boardtest`'s builder calls, the file-length cap, `PATTERN-file-length`, the `NewBolt` test callers and `retryOrGiveUp`. My context lacked a scan of every builder-package call in `boardtest` and the cap constant.
2. Ran `lym board show`, `retryOrGiveUp`'s lines and a gate report grep. My context lacked the board entry text, the function body and the shape of a `package_costs` row. `show` is not a `lym board` verb.
3. Ran `lym board get` and the first `package_costs` row through jq. The previous call's verb failed and its output was one JSON line.
4. Read the keys of a `latest` row and the `lym board` help. The first row had no `latest`.
5. Read the host of the first row with a `latest`, and grepped the board entry. My context lacked whether `latest` carries a host.
6. Read the board entry body for the quoted sentences. My context lacked the entry text the fix quotes.
