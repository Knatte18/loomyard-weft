```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fixer's change set.

1. **LOW**, `internal/farmserve/language.go:5` (F7): the twin sentence in the package doc was left unchanged.
   `internal/farmserve/doc.go:159` still reads "The dependency kind owns the dependency cache, the settings that point a run at it and the walk of its items."
   It omits the run preparation that the header now names.

2. **LOW**, removal of `internal/farmlisten/testdata/npmlock/README.md` (F1): the change description still cites it.
   `_lym/landing/summary.md:24` says "Its `README.md` names how it was made."
   The source is now `sources.txt`, with the project under `testdata/npmlock/vitest-workspace/` and a contract test in `npmlock_integration_test.go`.

Throwaway repositories: none.

Calls:
- One grep of the repository for README, recording-flag and "point a run at" references, and the docs' npm-lock text: my context lacked the other mentions.
- One grep of `_lym/landing/summary.md`: my context never showed the change description.
