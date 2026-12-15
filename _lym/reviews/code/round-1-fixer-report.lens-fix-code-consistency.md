```yaml
lens: fix-code-consistency
outcome: reported
```

No findings in the fixes themselves. One sibling site is outside what the review named (below).

- **F1:** `internal/orchcli/watch_test.go` now writes orch.yaml through `configengine.Set` and no longer hand-writes it. `configPath` is still used for the `MkdirAll`, so nothing is left unused.
- **F3:** the new summary bullet matches the `overvieworch.go` behaviour the review described.

**Set check for F1 (hand-written orch.yaml outside `orchengine`):** one remaining member, not named in the review.

- **LOW:** `internal/battencli/overview_test.go:775` writes orch.yaml with `writeOverviewFile(t, configengine.ConfigFile(prime.AnchorPath(), "orch"), []byte(tt.config), …)`. This is the same kind of stand-in `PATTERN-test-stand-ins` forbids for another module's config.
  - The fixer may leave it alone: the review did not name it, and its test rows write deliberately invalid YAML (`cycle_mode: bogus`), which `configengine.Set` would likely refuse.
  - It is a coverage note for the parent, not a defect in the fix.
- The other matches are not hand-writes:
  - `hubreconcile/decide_test.go:105` is a record literal.
  - `orchcli/smoke_live_test.go:47` was not read; I did not check how it writes orch.yaml.
  - `orchcli/refusal_integration_test.go:25` is a comment.

Calls made:
1. `grep` over `internal/**/*_test.go` for `ConfigFile(..."orch")` and `orch.yaml`, excluding `orchengine`. This was the only search the F1 premise needed, and my context did not hold it.
