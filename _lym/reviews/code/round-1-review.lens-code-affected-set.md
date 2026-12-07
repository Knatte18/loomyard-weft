```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything outside the touched lines that each change forces.

**Per change, the affected set I found and whether the diff covers it**

1. **`writeWhole`, `fetchWheel` and `holdWheels` change signature, and the shared `fetchFile` is new.**
   - The only callers are `internal/farmlisten/uvlock.go` and `dependencies.go`. No other caller or test exists (grep found none). Covered.
   - `uvlock.go:399` requires a `sha256:` hash on every wheel, so the new `fileDigest` never checks against an empty hex. Covered, and uv-lock behaves as before.
2. **The fetch log line changes from "fetching a wheel the farm lacks" with key `wheel` to "fetching a dependency file the farm lacks" with key `file`.** No test, doc or `docs/logging-inventory.md` entry names either form. Covered.
3. **`DependencySource.Client` is a new field.** Its one production builder is `internal/gatecli/farmattempt.go:184`, which leaves it nil and so uses `http.DefaultClient`. Covered.
4. **The new `DependenciesNPMLock` kind.** It is declared in `langtable` and has entries in all three registries named in `pattern/PATTERN-language-table.md`: `dependencyLayouts`, `hubDependencyKinds` and `serverDependencyKinds`. The registries' coverage tests pick it up. The literal-scan exemption for `npmlock.go` is added. Covered.
5. **The `typescript` row's dependencies change from `none` to `npm-lock`.**
   - `langtable_test.go:197` is updated.
   - The `DependenciesNone` refusal in `farmserve/dependencies.go:37` no longer applies to TypeScript, and no test asserts the old refusal for TypeScript.
   - The `docs/languages.md` farm-dependencies row is updated, and so is the comment in `languages.yaml`.
   - The row's `run_settings` set no `npm_config_cache` that would clash with the one `prepareRun` returns.
   - Covered.
6. **The new `runPreparer` seam and its call in `runner.go`.**
   - The `runRequest` doc comment, `farmserve/doc.go` and `runner.go` are updated.
   - `runRequest` is the only `RunAttempt` site in farmserve, so no other run path needs the call.
   - Two descriptions stay stale; see findings 1 and 2.
7. **The new `farmwire` npm layout (`NPMTarballVersion`, `NPMContentFile`).** The comments on `Dependency.Version` and the file root and `farmwire/doc.go` are updated, and so are the table tests. Covered.
8. **The new `package-lock.json` parser.** `pattern/PATTERN-sole-parsers.md` lists it. Covered.
9. **Links.** The second commit moves the link onto `fslink.CreateDirLink`, which satisfies `PATTERN-lym-files` "Filesystem links". Covered.
10. **The user-facing docs.**
    - `docs/gate-farm.md` and `internal/gatecli/farmdoc.go` both describe the hub fetch, the farm layout and the local causes.
    - `farmlisten/doc.go` and the doc comments on `WorktreeDependencies`, `LocalCause` and `Archive` are updated.
    - Covered.
11. **Commit messages.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The directive declares no PATTERN changes. Covered.

**Findings**

1. **LOW · consistency · `internal/lymdirs/dirs.go:429-432`.** The `FarmDependencyRootName` doc says "The kind's settings point a run at that directory". That is no longer true for every kind: `npm-lock`'s `settings` returns none, and its `prepareRun` points the run at its own cache, which links to that directory (evidence: `farmserve/node.go`, the `settings` and `prepareRun` methods).
   Fix: say that the kind's settings, or its run preparation, point a run there.
2. **NIT · consistency · `internal/farmserve/language.go:5`.** The file header lists what a dependency kind owns as "its dependency cache, the settings that point a run at it and the walk of its items". It leaves out the run preparation this diff adds to the same seam, at `language.go:262-268` (`runPreparer`).
   Fix: add that a kind may ready each run before its first command.

Tool calls:
- grep for callers of `holdWheels`, `fetchWheel` and `writeWhole`, tests naming "typescript", `DependenciesNone` users, the log message and doc mentions. My context held only the definitions, not every caller and test.
- grep of docs, `PATTERN.md`, `pattern/` and the farm doc.go files for TypeScript and npm farm mentions. I needed to find any doc the row change leaves stale.
- Read of the `typescript` row in `languages.yaml` and `Farm.Settings`. I needed to check the row's `run_settings` against the `npm_config_cache` that `prepareRun` returns.

I created no throwaway repositories.
