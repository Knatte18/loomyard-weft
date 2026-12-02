```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Checked, with one search per finding:
- **F1:** the only code literals of `claude.accounts` left are in doc comments (`doc.go:49`, `accountmigrate.go:1`, `:23`, `:76`, `:82`). No log or error string spells the key.
- **F2:** `accountmigrate.go` no longer calls `os.ReadFile` or `os.Stat`. The remaining `os.Stat` calls are the login checks in `accountpick.go`.
- **F5:** every caller of `loadAccountConfig` (`accountswitch.go:33`, `accountkeeper.go:25`, `claudeengine.go:175`, `accountverbs.go:42,66,88,232`) goes through the guarded `migrateRetiredAccounts`. `doc.go` and `docs/reference/claude-accounts.md:92` both state the account-directory condition.
- **F7, F9:** I found no other doc or help text that says `account show` writes nothing, or lists only gate slots under the Settings table. My grep was broad and noisy, so this is a limited check.

Unchecked: I did not search for other `TestExpiringQuota_Text`-style per-helper tests for F14, or for other `ShowAccounts` text consumers for F11.

Throwaway repositories created: none.

Calls made:
1. Grep of non-test Go files for `claude.accounts` literals, to check F1.
2. Grep of the account files for `os.ReadFile`/`os.Stat`, and of the tree for `loadAccountConfig` and `migrateRetiredAccounts` callers, to check F2 and F5.
3. Broad grep of docs, help text and `doc.go` for stale "writes nothing", migration and gate-slot wording, to check F5, F7 and F9. Its output was truncated, so I only saw the first matches.
