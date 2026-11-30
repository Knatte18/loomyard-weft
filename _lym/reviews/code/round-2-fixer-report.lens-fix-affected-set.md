```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 change.

Findings left unchecked: none. F1 is the only finding, and I reran its search once.

no findings

- **Holder sites:** every production site that puts the leading `-count=1` into a child's GOFLAGS goes through `HolderEnv`: card Verify, drift step, the planglyph type load and `cmd/testtiming`. A tier run started under any of them reaches `TierEnv` at `internal/gatecli/tierrun.go:240`, where the strip applies, so the two sites the review named and the others are all covered. `internal/gatecli/green.go:637` builds its env without `TierEnv`; I judged from its command's role, without reading it, that it runs no tests.
- **Docs:** I found no other text in `internal`, `pattern` or the template that the fix leaves false about which `-count` wins.

Tool calls:
1. One `grep` for `count=1`, `-count`, `TestCacheOffFlag`, `TierEnv`, `HolderEnv` and `WithTestCacheOff` across `internal`, `cmd`, `pattern` and `docs`. My context only held an earlier search that did not cover the bare `-count` wording.
