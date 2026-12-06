```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Searches rerun:
- F1: no `planHoldWrite` remains anywhere outside `.git`, `_lym` and `.lym`. That covers the production function, its doc comment, the test subtest and the allowlist entry. The `slices` import stays in use in `ownerplan.go` (lines 13, 59, 97). The `slices` import is added in `holdwrite.go`. `ownerplan_test.go` still uses `slices` and `reflect` elsewhere (lines 256, 275, 291).
- The removed `theirs` and `theirFix` locals have no remaining references. The only `theirFix` hit is `theirFixHold` at line 500, a separate local in a different test.
- F2 is moot because the entry it concerned is gone, so there is no set to cover.
- The parent's `go vet` and the tier0 and tier1 gates passed, which agrees with these searches.

Throwaway repositories created: none.

Tool calls:
1. One Bash call combining three greps: leftover `planHoldWrite` references, `slices` use in `ownerplan.go`, and the leftover locals and imports in `ownerplan_test.go`. My context showed the pre-edit file contents, not the post-edit tree.
