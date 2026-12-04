```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Task: check the change set through the fix-consistency lens, as an outsider.

- The old `-test-toolchains` literal and `farmToolchainsFlag` are gone from the repository. The only remaining uses are `farmwire.TestToolchainsFlag` at `internal/farmwire/pairing.go:41`, its registration in `cmd/lymfarm/main.go:208`, and the two gatecli `startServer` calls.
- `internal/farmwire/doc.go` lists `SwappedFlag` and `SlotsFlag` as frozen because a server of one build passes them to a server of another. The new constant is a test-only flag and carries no frozen claim, so the doc stays correct.
- The older `-test-` flag literals were left as the review said.
- The comment on `main.go:52` still describes `-test-toolchains` accurately.
- The F3 and F4 tests use the same lock names (`FarmToolchainLiveLockName` and `FarmToolchainStoreLockName`) that `provision.go` uses.

Tool calls:
1. Bash (`sed`/`grep`): read `internal/farmwire/doc.go` lines 95-112, and grepped the repository for remaining `-test-toolchains` and `-test-` literals. My context lacked both the doc's frozen-flag claim and any repository-wide search.

No throwaway repositories created.
