```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims in the fix's added or rewritten text against the code at HEAD and the working tree.

No findings.

- **Card 1 file list:** the Linux helpers that card 1's Intent names are declared in files the new `**Custom:**` list includes. The grep covered those helpers and `setGateKey`, not the cross-platform builders.
- **Card 1, "A move already begun":** the added paragraph is conditional, and nothing I checked contradicts it. The draft figures file the fixer printed already holds the before figures.
- **Card 8, `**After:** 1-gatecli-rig`:** the dependency is real, since card 8's remaining work relies on rig helpers that card 1 moves.

Tool calls:
1. One `grep` over `internal/gatecli/*_test.go` for the helper declarations, because my context had no locations for the Linux helpers.

No throwaway repositories created.
