```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I challenged each proposal and could not build a case that breaks any of them:
- **F1/F2 (shared kit and constants):** `accountkit` imports only the standard library. No enforcement scan wants a doc.go or an allowlist row for a new kit; `TestEnforcement_TestkitInvariant` checks imports only. The kit is imported only from `_test.go` files, which the importer rule allows. The `0o600` mode and `{}` content match what the loomcli helper wrote before, so behaviour there is unchanged.
- **F3 (remove the run directory on a failed seed):** `lymtemp.Remove()` returns nil when no run directory exists and otherwise deletes it. The added call runs just before `os.Exit(1)`, so nothing depends on the directory afterwards.
- **F4 (doc wording):** a doc-only change.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep` of `internal/testkit/doc.go` and `docs` for a kit registry, plus `sed` of `internal/lymtemp/lymtemp.go:55-75`. My context lacked any kit list and the `Remove` semantics.
