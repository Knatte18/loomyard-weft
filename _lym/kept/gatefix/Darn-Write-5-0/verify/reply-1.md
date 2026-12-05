Fixed both failures with one commit, `fix: allowlist the account-directory trial binaries in the link and cwd guards`.

- `TestFslinkOnly_NoRawLinkCalls` and `TestEnforcement/tree-scan` flagged the `//go:build ignore` research binaries under `docs/research/platform/account-dir-trials/`.
  They make no lym link and resolve no lym root, like the landlock trials.
  I added an `account-dir-trials/` entry to `allowedLinkCalls` in `internal/fslink/linkcalls_enforcement_test.go` and to `enforcementAllowlist` in `internal/lymcwd/enforcement_test.go`.
  No product code or assertion changed.

`lym gate test --gate darn-write` passes: tier1 and guard tier0 both report no failures.
The run did not lint comments, and I did not run `lym loom lint-comments`.
