```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F4 change set for twin literals and cross-references left unchanged.

**Findings**

- LOW. `internal/shuttleparity/seats_test.go:99,114` still holds the literals `".claude-account1"` and `".credentials.json"`. This is the same duplication F2 removed from the two battencli test files and loomcli's helper, and the F2 fix did not touch it. F2's premise named only the battencli and loomcli sites, and the literals sit in a separate fixture there. Evidence: my grep over `*_test.go` outside `claudeengine`, which returned only these two lines. I did not read the file, so I can't say whether it needs the kit or can take the constants alone.

Everything else the change touches agrees:
- `testmain_integration_test.go` no longer uses `path/filepath`, and I saw no leftover use of it.
- `accountpick_integration_test.go` and `smoke_helpers_test.go` both import `accountkit`.
- `go vet` and the tier0 gate passed on the three packages.
- `internal/testkit/doc.go` has no per-kit listing to update.
- `enforcement_test.go` asks a new kit for nothing beyond imports, and `accountkit` imports only the standard library.

**Calls made**
1. `grep` over `*_test.go` for the two literals outside `claudeengine`, to find twins F2 left untouched. My context held only the review's named sites.
2. `grep` of `internal/testkit/doc.go` for kit names, to see whether it lists kits and needs a row for `accountkit`. My context did not hold that file.

No throwaway repositories created.
