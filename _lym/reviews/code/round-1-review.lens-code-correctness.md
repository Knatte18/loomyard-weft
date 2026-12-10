```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each changed function and branch, I ran one concrete input through the code and judged the result.

**Per-function list**

- `scankit.File.AST`
  - Case: two goroutines call `AST(t, SharedMode)` on the same shared `File` while a third asks for mode 0.
  - Result: correct. The map is read under `mu`, each mode is parsed once through `sync.Once`, and the shared `token.FileSet` is safe for concurrent use.
  - Case: a file with a parse error.
  - Result: correct. The error is cached, and every caller fails through its own `t`.
- `scankit.File.FileSet`
  - Case: called before any parse.
  - Result: correct. It returns a non-nil empty set.
- `scankit.Walk`, base selection
  - Cases: `Base` empty; `Base` equal to the root with a trailing slash; `Base` set to a temp directory.
  - Result: correct. `filepath.Clean` handles the trailing slash, so the first two use the shared module tree and the temp directory uses `diskSource`.
- `collect`, a root that is a file
  - Cases: `sub/b.go` matches and is yielded; `sub/notes.md` does not match and is skipped; a missing root makes `Lstat` fail and the error is returned.
  - Result: correct, and the same as `filepath.WalkDir` before.
- `collect`, an empty `Roots`
  - Case: `Roots` is nil.
  - Result: it defaults to `"."` and walks the whole base. That is correct for scankit, but it matters to the new callers (see the finding below).
- `collectDir`
  - Cases: a skip-set subdirectory and a testdata subdirectory are skipped; a shallow walk skips every subdirectory; an entry that is a symlink to a directory is treated as a file, as `WalkDir` did before; a `readDir` error is returned.
  - Ordering: lexical, because `os.ReadDir` sorts.
  - Result: correct.
- `moduleTree.readDir` and `moduleTree.file`
  - Case: the first call fails (for example, a permission error).
  - Result: correct for one run. The error is cached and returned to every later caller, which is consistent.
- `readFile`
  - Case: `filepath.Rel` with the module root as `base`.
  - Result: correct.
- `moduleDirsWithPrefix`
  - Case: no directory under `internal/` matches the prefixes.
  - Result: it returns nil, so the caller's `Walk` gets `Roots: nil`. That case is the finding below.
- `scanDeniedRecoveryGoFile` and `scanRetiredStepsGoFile`
  - Case: a Go file holding a string literal with a denied form.
  - Result: correct. `f.Rel` is relative to the module root, the same as the old `rel`, and line numbers come from the shared file set.
- The text-surface walks with `Exts: [""]`
  - Case: `contracts/specs/x.md` and `contracts/specs/y_test.go`.
  - Result: correct. `HasSuffix(name, "")` is always true and the Prod filter drops `_test.go`, as before.
  - The roots hold no testdata or skip-set directories today, so the file set is unchanged.
- The Go-module walks of `norecoverydeny` and `websterretiredsteps`
  - Case: `internal/shedrecipe/testdata` and `internal/loomrecipe/testdata`.
  - Result: correct today. The old walk entered these directories and the new one skips them, but they hold only `.yaml` files, so no `.go` file is dropped.
- `strictDecodeFindings`
  - Case: a `DisallowUnknownFields` call in a file parsed from its absolute path.
  - Result: correct. Setting `position.Filename = rel` makes the text the same as before.
  - Case: a parse error.
  - Result: the guard now fails through `t.Fatalf` instead of a listed failure. It still fails, with a different message and an early stop.
- `findLongLiteralSleep`
  - Case: an unparsable test file.
  - Result: correct. The old not-found path is unreachable, because `tierPurityFailures`' caller has already failed in `f.AST`.
  - The evidence position uses `f.Abs`, the same as before.
- `goLiteralHits`
  - Case: a literal on line 3.
  - Result: correct. It returns "line 3" from the shared file set.
- `tierPurityFailures`, now taking a file set
  - Case: the unit test passes a fresh file set.
  - Result: correct.
- Mode changes (`ImportsOnly`, mode 0 or `SkipObjectResolution` to `SharedMode`)
  - Case: the guards that read `Imports`, `Decls`, `BasicLit` or `SelectorExpr`.
  - Result: correct. No moved guard reads `.Obj` or comment nodes; the only `file.Comments` readers parse for themselves or already used `ParseComments`.

**Findings**

1. LOW, `design`, `cmd/lym/norecoverydeny_test.go:393-409` and the walks at `:476` and `cmd/lym/websterretiredsteps_test.go:955`
   - Summary: when no directory under `internal/` matches the prefixes, `moduleDirsWithPrefix` returns nil.
     `scankit.Walk` then defaults `Roots` to `"."` and scans every non-test Go file in the module, not none.
   - The old loop scanned nothing in that case, so the guard silently widens: for example, after a rename of every `webster*` package for the retired-steps guard.
   - Evidence: the empty-`Roots` default in `internal/testkit/scankit/scankit.go` (diff `004`, the `roots = []string{"."}` context around line 267), and `moduleDirsWithPrefix` in diff `001`, lines 395-408.
   - Fix: return early or fail when the list is empty, or skip the second `Walk` when it has no roots.

2. NIT, `design`, `cmd/lym/tolerantrecords_test.go:83`
   - Summary: an unparsable module file now ends the guard with `t.Fatalf("parse …")` from `File.AST`.
     Before, it was a listed `"&lt;rel&gt;: &lt;err&gt;"` failure that let the scan go on and report other findings in the same run.
   - The guard still fails, but its failure text and completeness change.
   - Evidence: diff `001`, lines 795-801; diff `004`, lines 82-84.

I made no tool calls and created no throwaway repositories.
