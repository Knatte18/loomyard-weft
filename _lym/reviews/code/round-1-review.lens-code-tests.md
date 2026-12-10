```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for the test that would fail if it broke.

**Critical behaviour → the test that pins it**

1. A walk over the module root shares its `File` values across walks, including a walk whose `Base` equals the root: `TestWalk_ModuleRootFilesAreSharedAcrossWalks` (`internal/testkit/scankit/scankit_test.go:101`) checks pointer identity.
2. One parse in `SharedMode` serves every walk: the same test checks the AST is the same pointer (`scankit_test.go:119`).
3. A walk over any other base reads afresh: the same test, last assertion.
4. A root that is a file is yielded when it matches and dropped when it does not: the new "file root" row in `TestWalk_Filters` (diff 004, line 306).
5. The skip set and shallow walks still hold after the rewrite to `collectDir`: the existing rows of `TestWalk_Filters`.
6. The detectors whose signatures changed still detect: `goLiteralHits` through the `literalTests` subtests, `findLongLiteralSleep` through `TestFindLongLiteralSleep_DetectsAllArgumentForms`, `tierPurityFailures` through `TestTierPurityFailures`, and `strictDecodeFindings` through the detector subtest of `TestTolerantRecords_NoStrictJSONDecode`.
7. `File.AST` returns a parse in the mode asked for, once one shared `File` has been parsed in another mode: **none**.
8. The rewritten text-surface walks in `norecoverydeny` and `websterretiredsteps` (`Exts: []string{""}` over `contracts/specs`, `contracts/stencils`, `plugins/ly/skills`) scan any file at all: **none**.

**Findings**

- **MEDIUM · design** · `internal/testkit/scankit/scankit_test.go:85` (`TestWalk_FileContents`)
  - **Summary:** no test pins that `File.AST` keys its cache by mode.
  - **Why it matters:** module-root `File`s are now shared across every test of a binary. Module-root guards across `internal/` and `cmd/` ask for different modes: 13 `.AST(t, parser.ImportsOnly)` sites, 16 `.AST(t, 0)`, plus several more. If the per-mode map collapsed back to first-mode-wins, which is what the old per-`File` cache did, a full-parse guard could get an imports-only tree with no `Decls`. It would then pass vacuously and let wrong code land.
  - **Evidence:** `TestWalk_FileContents` checks only `Name.Name` (`scankit_test.go:92`), which an `ImportsOnly` tree also holds, and same-mode identity (`:95`). The new test compares only `SharedMode` to `SharedMode` (`:119`). The per-mode cache is in diff 004, lines 72-86.
  - **Fix:** add assertions to `TestWalk_FileContents`. Parse one file first with `parser.ImportsOnly`, then with `0`. The second tree must hold the file's function declaration (non-empty `Decls`), and the two trees must be different pointers.
- **MEDIUM · design** · `cmd/lym/norecoverydeny_test.go:173` and `cmd/lym/websterretiredsteps_test.go:92`
  - **Summary:** nothing fails if the new text-surface walk scans zero files.
  - **Why it matters:** the walk is new in this diff and depends on the `Exts: []string{""}` trick. `RequireFloor(t, scanned, 20, …)` is taken over the sum of both walks (`norecoverydeny_test.go:176`, `websterretiredsteps_test.go:99`). The Go half alone yields 413 non-test files under `internal/loom*`, `internal/shed*` and `internal/webster*`, and 70 under `internal/webster*`. If the text walk matched nothing, the guards would stop checking specs, stencils and skills and still pass. A denied recovery form or retired step could then land in a stencil.
  - **Evidence:** the `ScanSelfCheck` tests (`norecoverydeny_test.go:190`, `websterretiredsteps_test.go:113`) call the matcher on planted text, not the walk.
  - **Fix:** keep the text walk's count separately and require a floor on it in each guard, for example `scankit.RequireFloor(t, textScanned, 20, "… text surfaces")`.

No narrow tests that one broad test could hold: the "file root" case is a row in an existing table, and the new sharing test covers a behaviour no existing test covers.

Tool calls:
1. One grep over `scankit_test.go` test names and `AST` calls, the test functions of the two guards, the `.AST` mode tally across the repository, and the file counts under the scanned module directories. My context held the diff hunks only, not the existing tests or those counts.

I created no throwaway repositories.
