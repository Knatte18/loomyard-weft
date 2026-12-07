```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the goal points of the amended board entry, and each goal point back to the changes that build it.

**Per change → decision**
- C1 `internal/importimpact/` (new): `derive.go`, `closure.go`, `reader.go`, `doc.go`, `derive_test.go`, `testmain_test.go` → G1 (shared derivation, drops, closure, test selection, fallbacks, skipped dirs) and G2 (Reader interface).
- C2 `internal/pythonimpact/`: `reader.go` added, `narrow.go` deleted, `derive.go` slimmed, `Imports` → `importsOf` in `lex.go`, `isTestFile` moved into `changedtests.go`, `doc.go`, tests given the row argument → G3 (Python keeps its reader, the `.pyc`/`pyvenv.cfg` drops and `ChangedTests`). The `isTestFile` move is forced by deleting `narrow.go`.
- C3 `internal/gatecli/pythonscope.go` passes `cfg.Language()` → forced by C2's new row parameter, which G1 needs ("test file selection by the row's plan.test_files").
- C4 `internal/gatecli/redfirstpython.go` uses `pythonimpact.Reader{}.TestSide` and drops `isTestSide` → G3 (python-checkout's test-side check reads the reader's rule).
- C5 `internal/langtable/langtable.go` adds `NamesTestFile` and refactors `IsTestFile` → forced by G1 test selection, so Python's selection stays name-only and unchanged.
- C6 `internal/langtable/langtable.go` adds `ToolchainNodeDist` and `"node-dist"` → G6 (node-dist declared in langtable).
- C7 `internal/farmlisten/`: `node.go`, the `hubToolchains` entry, `doc.go`, the `provision.go` doc lines, `export_test.go`, `node_test.go` → G7 (hub side) and the D12 acceptance test.
- C8 `internal/farmserve/`: `node.go`, the `serverToolchains` entry, `doc.go` → G8 (server side, no cache or home).
- C9 `docs/languages.md`, `docs/overview.md`, `docs/python-hub.md` → forced by C1, C2 and C7 (the docs describe the moved packages and the new kind).
- C10 `pattern/PATTERN-language-table.md` adds the import-closure bullet → G5.

**Per decision → changes**
- G1 importimpact with derivation, drops, closure, test selection, fallbacks, skipped dirs → C1, with C3 and C5.
- G2 reader interface (specifiers, resolution, forced Whole, select-below, test side, path drops) → C1 (`reader.go`).
- G3 pythonimpact keeps its reader, drops and `ChangedTests`; python-checkout reads the reader's rule → C2, C4.
- G4 importimpact in the literal scan's exempt set → **none**. `internal/langtable/literalscan_enforcement_test.go` is unchanged over the range (empty `git diff --stat`).
- G5 PATTERN-language-table background gains `counterKinds` and the import-closure packages → C10 adds the import-closure part. `counterKinds` was already at the base (`pattern/PATTERN-language-table.md:36` at a1c7eff), so nothing is missing there.
- G6 node-dist declared in langtable → C6.
- G7 hub side: version, root, layout check, local causes, kept entries → C7.
- G8 server side, located by `program_path` and `version_pattern` → C8.
- G9 no row names node-dist → kept: `internal/langtable/languages.yaml` is unchanged over the range.
- Exports (importimpact called by pythonimpact, `TestSide` called by gatecli, both registries) → C2, C4, C7, C8.
- Added after Discussion (parent): unobserved npm and vitest facts stay unpinned → no code asked of this part. No change, none needed.
- Added after Discussion (arbiter): F1, the four facts pinned by the D11, D13 and D14 tests → no code asked of this part. No change, none needed.

**Findings**

1. MEDIUM · class `decision` · `internal/langtable/literalscan_enforcement_test.go:43`
   - Summary: the amended goal asks for "importimpact in the literal scan's exempt set", and the diff does not add it.
   - The change description (`_lym/landing/summary.md:52-54`) says why: importimpact holds no row literal, and `exempt.RequireNoStale(t)` (`literalscan_enforcement_test.go:152`) refuses an exemption that matches nothing. That reason holds up: `derive.go`'s `skippedDirs` are not row facts, and every extension comes from the row.
   - The record does not have this departure as an `Added after Discussion` entry, though. The fixer cannot add the entry without failing the stale check.
   - Fix: leave the code as it is and defer to the run's parent, who rules on dropping this goal point.

No other unrequested scope: every hunk traces to a goal point, or is forced by one that does.

Not a finding: G7's "with their symlinks" reads as "the links travel", and D12's body says they travel resolved, as uv-python's do. The diff sends `bin/npm` and `bin/npx` resolved. Whether a resolved `bin/npm` works is a correctness question, not scope.

Tool calls:
- `git show` of the base PATTERN background, plus `git diff --stat` of `languages.yaml` and the literal-scan test: to confirm `counterKinds` was already at the base and that neither file changed, which my inherited context did not show.

I created no throwaway repository.
