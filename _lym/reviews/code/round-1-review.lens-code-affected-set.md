```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads, calls or asserts it outside the touched lines.

**Per change, the set found and whether it is covered**

1. **`scankit.File.AST` now caches one parse per mode, `File.FileSet` is never nil, and `File` is shared across walks over the module root.**
   - Set: every `.FileSet()` caller in `internal/` and `cmd/` (stopclass, langtable, fslink, shuttleengine, loomcli, lymcwd, shuttleparity, planglyph, fabricengine, configreg, reedengine, and the cmd/lym guards).
   - None of them checks for nil or reads `FileSet` before calling `AST`, so the new contract breaks none of them.
   - Read-only rule: a search for AST or Data mutation in `_test.go` files (`ast.SortImports`, `FileExports`, `FilterFile`, `astutil.Apply`, assigning `.Decls`/`.Imports`, writing into `f.Data`) found nothing that touches a scankit file.
   - The `WriteFile` hits into a "root" variable are temp hub roots, not the module tree, so the life-of-binary cache serves nothing stale.
   - Docs: `docs/overview.md:2604-2606` and `pattern/PATTERN-test-isolation.md:213,223` describe scankit at a level the change leaves true.
   - Covered.
2. **`scankit.Walk` and `collect`: the module source versus the disk source, decided by comparing the cleaned `Base` to `Root`.**
   - Set: the `Options{Base:…}` callers (shuttleengine, fslink, lymcwd, shuttleparity, and the cmd/lym fixture subtests). Each passes a temp or fixture base, or a base other than the root, so each still reads afresh as before.
   - Covered.
3. **Changed helper signatures:** `goLiteralHits`, `findLongLiteralSleep`, `strictDecodeFindings`, `tierPurityFailures`, `scanDeniedRecoveryGoFile`, `scanRetiredStepsGoFile`, and the new `moduleDirsWithPrefix`.
   - Every caller sits in the diff: `agentmessaging_test.go:140,195`, `tiersleepforms_test.go:63`, `tierpurity_test.go:113,218,263`, `tolerantrecords_test.go:71,83`, `norecoverydeny_test.go:172-173`, `websterretiredsteps_test.go:95-96`.
   - `hasAnyPrefix` still has its caller at `norecoverydeny_test.go:146`.
   - Covered.
4. **`websterretiredsteps` now depends on `moduleDirsWithPrefix` in `norecoverydeny_test.go`.**
   - The `PATTERN-test-speed` watch-marker rule (`pattern/PATTERN-test-speed.md:212-215`) requires a helper in another file to be among the watched patterns.
   - The marker at `websterretiredsteps_test.go:84` already lists `cmd/lym/norecoverydeny_test.go`, and both guards list `internal/testkit/scankit/*.go`.
   - Covered.
5. **The scan surface of the rewritten norecoverydeny and websterretiredsteps walks.**
   - Rule document: `pattern/PATTERN-refusal-way-forward.md:38-39` says the scan covers `contracts/specs/`, `contracts/stencils/` and `plugins/ly/skills/`, plus the non-test Go files of the bound modules.
   - The walks now skip testdata and skip-set directories. None exists under those roots today, and the testdata directories under `internal/shedrecipe` and `internal/loomrecipe` hold only `.yaml` files.
   - The document therefore still matches what is scanned. Covered.
6. **Research study preamble and index entry.**
   - Under `PATTERN-research-preamble`, the status `acted-on` is one of the four allowed values and the field set is unchanged.
   - The index outcome opens with no status word ("rank 7 is built…"), as an acted-on entry must.
   - The preamble's 7.7 and 9.0 s agree with the index's "8 to 9 s".
   - The report body is unchanged.
   - Covered.
7. **Commit messages and departures.**
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers appear in the range, and none is needed for an affected-set change.
   - The claim "Every guard that walks the module through scankit calls t.Parallel" holds: no serial cmd/lym test that walks or parses the module through scankit is left.
   - Covered.
8. **Declared PATTERN changes:** the directive declares none, so there is nothing to land.

**Findings**

None. Every member of every affected set is left correct.

Tool calls:
1. A search for callers of the changed helpers, and for docs and pattern files that mention scankit and these guards. The context lacked the callers and doc mentions outside the diff.
2. Read the scankit mentions in the pattern files and overview, the refusal-way-forward surface lines, and the report's rank lines. The context lacked the exact wording.
3. Read `docs/overview.md:2600-2624`, to check its scankit description against the new behaviour.
4. Read the watch-marker rule and both guards' `//lym:watch` markers. The context lacked the marker lines and the rule text.

No throwaway repository was created.
