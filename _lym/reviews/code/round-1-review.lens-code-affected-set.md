```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. For each change the diff makes, find what calls, reads, asserts or documents it, and report any member the diff leaves wrong.

**What each change reaches, and whether the diff keeps it right**

1. **`carryMovedRunSettings` no longer takes `walkHooks`.** Its callers are `walk.go:155` and `carry_test.go`, both updated, so that part is fine. One member is left wrong: `boardengine.RewriteEntrySettings` still takes an `afterSave` parameter that no caller now fills (finding F1).
2. **`walkHooks.afterRunSettingsCarrySave` and `EnsureFailingRunSettingsCarry` removed.** No reference is left in code, docs or fixtures. Covered.
3. **`markMergeRecord` and `markForeignMerge` no longer return a clear func.** The one caller left, the concurrent-walks test, is updated. Covered.
4. **Removed test helpers** (`commitTemplate`, `assertLoomDefaultRecommitted`, `unpushedHubWide`, `arrangeUnpushedHubWide`, `moveUpstream`, the `boardkit` import). Nothing references them any more. Helpers that stay are still used: `lastWriteCommitFiles` at `ensure_integration_test.go:512`, `deleteBoardLoomDefault`, `loomDefaultRel` and `newPrimeOnlyHub`. Covered.
5. **Removed or renamed test names** (`TestEnsure_SkipsAMidMergeWorktreeAndRetries`, `TestEnsure_UnpushedHubWideCommit`, `TestEnsure_KeepsARefusedBeamValueInTheBoardAndStamps`, `TestEnsure_HeldLockTimesOutWithoutStamping`). They appear only in dated measurement records under `docs/research/speed/*` (calls.tsv, tests.tsv, json data, the 2026-11-06 report). Those records describe past runs and are exempt. No current doc, gate config or keep marker names them. Covered.
6. **The two beam log lines merged into one** (`beamdefaults.go:66`). No test, doc or fixture asserts the old wording. The package doc at `doc.go:108`, "A prime mid-merge leaves both files as they are.", is still true. Covered.
7. **`moveLines` now takes pre-filtered settings** (doc changed). Its only callers are the two sites in `beamdefaults.go`, both of which pass `planBeamMove(...).reported`. Covered.
8. **New `decide.go` helpers** (`walkOutcome`, `classifyCommitFailure`, `missingAccountLetters`, `primeTakesBeamMove`, `planBeamMove`). Their callers are `walk.go`, `beamdefaults.go` and `accountletters.go`. Each is reachable from a `main` package through `Ensure`, so PATTERN-test-only-code holds. Covered.
9. **The package doc's account of the walk's skips** (`doc.go:38-39`, mid-merge leaves the stamp absent). Behaviour is unchanged, so it is still accurate. Covered.
10. **The research study acted on.** Both the report preamble and the README index entry are updated, the status stays `open`, and the index outcome opens with "open;". PATTERN-research-preamble is met. Covered.
11. **Rubric items.**
    - Declared PATTERN changes: none declared, none needed.
    - Stencils: none touched.
    - Commit messages: neither commit carries a `Pattern-Departure:` trailer, and none is needed. No `Loosened-Check:` trailer either; whether removed assertions need one is outside this lens.
    - Package budget: no `gate.package_budget_exempt` entry for `internal/hubreconcile` was found in `_lym/config`, so no ceiling needs lowering.

**Findings**

- **F1 — LOW — design — `internal/boardengine/runsettings.go:30-33`.** `RewriteEntrySettings` keeps its `afterSave func() error` parameter and its doc line ("afterSave, when non-nil, runs under the write lock…"). Its only caller, `walk.go:531-549`, now always passes `nil`: the diff removed `afterRunSettingsCarrySave`, the one non-nil source. That leaves a dead test seam in production code. Evidence: a search for `RewriteEntrySettings(` finds only `walk.go:531` outside `runsettings.go`, and `walk.go:549` passes `nil`. The fix is to drop the parameter and its doc line, and pass nothing at `walk.go:549`. Since that is a `boardengine` edit outside the record's package, a board note would also do.

**Tool calls**
- A search for references to the removed symbols and test names, use counts of the helpers left in the test files, the old log texts, and budget entries. My context held only the diff and the definitions, not repository-wide references.
- A search of `_lym/config` for budget keys, `hubreconcile/doc.go` for mid-merge wording, and `boardengine/runsettings.go:25-40` for the `afterSave` doc, plus the remaining `lastWriteCommitFiles` callers. My context lacked the package doc, the parameter's doc text, and whether any test-only helper was left orphaned.

No throwaway repositories created.
