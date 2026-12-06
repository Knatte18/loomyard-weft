```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F2:** `landingHub` is now called twice: once by the merged landing parent test (`dobbydeps_integration_test.go:731`) and once by `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` (`:1006`). The fixer kept the second on its own rig, with a stated reason that I did not test. `orchMailHub` is called once, at `dobbynoticestamp_integration_test.go:119`. Every test the review named is folded in, and no other caller of either helper remains.
- **F1:** the study is referenced only from `docs/research/README.md:452` (the index entry) and its own report, and both were updated. No other file cites it.
- **Not checked:** F3, which is a `decision` finding and not the fixer's to fix.

Throwaway repositories created: none.

Tool calls:
1. `grep` of `landingHub(` and `orchMailHub(` under `internal/`, to rerun F2's caller search for callers outside the edited spans.
2. `grep` of `test-time-remeasure-2026-12-06` across `.md` files, to rerun F1's search for other places that cite the study.
