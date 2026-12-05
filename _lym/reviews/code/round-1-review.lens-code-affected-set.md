```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed symbol, output and message, I checked what else calls, reads, asserts or describes it, and whether the diff leaves any of that wrong.

**What each change reaches, and whether it is covered**

- **Removed `scoperRedFirstMode`, `scoperSources`, `scoperLanguages`; the go/none/dotnet/python constants moved to `scoper.go`.** Callers: gateslot `config.go`, `RedFirstMode`, `NarrowingTrusted`; gatecli `farmroute.go`. No other reference is left anywhere (grep). Covered.
- **Validation message, now `want go, none, dotnet or python`.** Asserted only by `TestLoadConfig`'s "unknown scoper" row, which the diff updates. No doc or stencil quotes the old text. Covered.
- **`noteScoper` and red-first help text, no longer "neither go nor dotnet".** No test asserts the old text.
  - Several places still say "neither go nor dotnet": `contracts/stencils/darn/darn-template-write.md:124`, `contracts/recipes/darn-recipe.yaml:137`, `internal/loomshed/redfirstgate.go:42`, `internal/loomshed/doc.go:79`, `internal/shedrecipe/doc.go:88`, `docs/overview.md:1236`.
  - All of them stay true: python is neither go nor dotnet, and its red-first passes. Covered, no finding.
- **"selected no test class" stderr line, whose noun now comes from `TestUnit`.**
  - Asserted by `tiers_test.go:400` and `scopes_integration_test.go:589`, both under dotnet, whose unit is still "test class". Covered.
  - Shared comments still name only the dotnet case. Finding F1.
- **`derivedShare`, `diffScopeByDir`, the new `assignShare` signature, and the derive error renamed to "cannot derive the scope of the diff".** Callers are `dotnetScope` and `pythonScope`. No test or doc quotes the old error text. Covered.
- **`farmLanguage` returns "" for python; new `farmBar` reason.**
  - Callers: `farmBar`, `runFarm`, `farmPrograms`, `farmDependencies`, `startWait` and the listener in `farm.go:139`. `farmBar` stops the per-run callers first, and `farmPrograms` drops an empty program.
  - The listener is not guarded. Finding F2.
- **buildcache trims keyed by `BuildCache`.** Callers: `cleanupcli/segments.go:153` and `beamcli/dobbyprime.go:41` pass `cfg.Scoper` unchanged. The test `cleanup_integration_test.go:212` expects none to be skipped, and none's row names no cache. Covered.
- **`GoExtras` and `Scope` reads in `only.go`, `run.go`, `green.go`, `tiers.go`, `scope.go` and `dobbyprime.go`.** No string literal of a scoper name is left in production code (grep). Covered.
- **`sourceFilePattern` gains `py`.**
  - `shellEditPattern` and `redirectWritePattern` read it.
  - The prose in `docs/overview.md:768` and in `shellEditRefusal` says "source file" in general and names no extension.
  - Tests: an integration row and the new tier0 test. Covered.
- **Docs.** `docs/overview.md` has the package line and the scoper-table and python sentences. `gatecli/doc.go` is updated, and `docs/dotnet-hub.md` needs no change. No `PATTERN.md` change is declared, and the diff makes none. Covered.
- **Commit messages.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and its claims match the diff. Covered.

**Findings**

- **F1 — LOW, consistency.** Location: `internal/gatecli/scope.go:40,44,56,70,182` and `internal/gatecli/tiers.go:57,297`.
  - Summary: several shared gatecli comments still describe only the dotnet case, and the python scoper now uses these same paths.
  - `scope.go:56` and `:70` say "noTests means the dotnet scoper found changes but no test class naming them", but `pythonScope` now sets `noTests` too (`pythonscope.go`).
  - `scope.go:40` and `:44` say a `moduleTargets` holds "Go package arguments, or the test project of a dotnet share", but a python share's targets are test file paths.
  - `scope.go:182` names only `dotnetScope` as a derivation.
  - `tiers.go:57` and `:297` say "selected no test class".
  - Evidence: the grep output for `scope.go` and `tiers.go`, and `pythonscope.go` in diff 004, lines 307–318.
- **F2 — LOW, consistency.** Location: `internal/gatecli/farm.go:139-144`.
  - Summary: `farmLanguage` now returns an empty language for the python scoper, and `farm.go` does not guard against it.
  - On a python hub, `lym gate farm listen` passes that empty language to `farmlisten.CallerToolchain`. `hubLanguageOf("")` then fails, and the listener logs the warning "the farm's runs use the farm's own toolchain, since this machine's is unknown". That warning is misleading: under python no run is sent to the farm at all, because `farmBar` stops it.
  - The listener's `farmExtraToolchains` call also receives the empty language as `own`.
  - Evidence: `farm.go:139-144` and `farmlisten/provision.go:60-65`, both read; the new `farmLanguage` doc comment in `farmroute.go` (diff 004, lines 191–203).

No throwaway repositories were created.

Tool calls:
1. Grep for the old messages and the removed symbols across the repo, to find stale readers outside the manifest.
2. Grep for scoper-value prose in docs, contracts and config packages, plus tests of the red-first note, to find docs and asserts outside the manifest.
3. Grep for config docs and shell-guard source-list prose, to find readers of the extension list and the scoper values.
4. Grep for scoper-keyed and red-first-mode prose in docs and doc.go files, to check the descriptions the diff did not touch.
5. Grep for dotnet-only comments in shared gatecli files, to find comments the python path now makes stale.
