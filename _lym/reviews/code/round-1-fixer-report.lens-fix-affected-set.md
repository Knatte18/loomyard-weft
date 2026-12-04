```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

F1's set is every site that names the `-test-toolchains` flag. I reran its search over `.go`, `.md` and `.sh` files, excluding `_lym` and `.lym`, and every member is covered:
- The only definition is `internal/farmwire/pairing.go:41`, and `farmToolchainsFlag` has no remaining use.
- Both gatecli `startServer` sites now use `farmwire.TestToolchainsFlag`, at `farmrun_integration_linux_test.go:232` and `farm_integration_linux_test.go:275`.
- `cmd/lymfarm/main.go:208` registers the flag through the constant.
- The one remaining literal is the prose comment at `cmd/lymfarm/main.go:52`, which is documentation and not a code site.

I left F3 and F4 unchecked, since they are test additions rather than set findings, and I skipped F2 as a `decision`-class finding.

Tool calls:
1. `grep -rn` for the flag name and both constant names across the worktree: it checks that F1's set is covered, which my context did not hold.

I created no throwaway repositories.
