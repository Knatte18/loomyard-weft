```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set against its surroundings.

**Findings**

- **LOW** — `internal/gatecli/farmdotnet_integration_linux_test.go`, the doc of the `gate` closure, beside the reworked `APackageThisMachineLacksFailsTheRunNamingIt`.
  - The doc still says the closure "returns its output and the record it wrote last".
  - The reworked subtest calls it (`out, _ := gate(t, 1, farmHost...)`) for a refused call, which writes no record, as the subtest itself asserts.
  - For that call, `records[len(records)-1]` is the earlier local run's record, so the doc needs to say it returns the hub's latest record, which a refused call leaves as it was.

I found no other disagreement in `internal/gatecli/doc.go`, `docs/gate-farm.md`, the doc comments of `runFarmAttempt`, `farmTree` and `runFarm`, the `internal/farmlisten` package doc, or `_lym/landing/summary.md`. The Go fallback test in `farmmodules_integration_linux_test.go` still matches the unchanged Go path, and my searches showed no `pattern/` rule that states the old .NET fallback.

**Tool calls**
- `git grep` with an `_lym` exclusion pathspec: failed on the pathspec syntax and read nothing.
- `git grep` for fallback, stays-local and `dotnet restore` wording: my context held only some of the files that could state the old behaviour.
- `git grep` over `pattern`, `docs`, `plugins` and the farm-related packages for farm fallback and refusal rules: my context lacked those files.

No throwaway repositories created.
