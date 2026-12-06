```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F1: `startFarmProcess` has two callers, `StartFarm` and `StartUnprivilegedFarm` (`farm_linux.go:33`, `:51`). The user-namespace clause is now conditional on `CLONE_NEWUSER`, so `StartFarm` keeps its message and `StartUnprivilegedFarm` gets the plain one.
- F2: the only other place that states the exemption bound is `pattern/PATTERN-test-isolation.md:193`. It already names both starts, matching the new `lymbin.go:6-7` text.
- The other hits are unrelated. `docs/gate-farm.md:264` and the research doc talk about the host restriction, not the bound.

Throwaway repositories created: none.

Tool calls:
1. One `grep` over the repo's Go and markdown files for `startFarmProcess` and both namespace phrasings. It covers callers and every restatement of the bound, which my context lacked.
