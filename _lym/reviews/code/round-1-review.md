---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/landing/summary.md:38
    summary: The Measurements section names neither the command, its tier nor its --gate key, and no figure carries a sign that the run reached the guards, which are tier0 and only run under parent-align and finalize
    fix: "In the `## Measurements` section of `_lym/landing/summary.md`, name the exact command the four runs used (the `lym gate test` call with its `--gate` key, its tier and the `cmd/lym` package), and add a column holding a sign that each run executed the changed guards, such as the count of tests that ran or passed in that run, taken from the run's output. Unverified: whether the output of the four runs is still on disk; when it is not, run the after side again twice on this branch with the named command and replace the two After rows with those runs, figures and counts together. The before side stays as it is; F2 covers it."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:13
    summary: "The before runs ran beside other test runs and the after runs ran alone, as the description admits, yet the study's preamble and index entry state the fall from 19.4 and 21.5 s to 7.7 and 9.0 s as the rank's effect, with no word of the load gap"
    fix: "For the run's parent. A fair before figure needs two runs at the merge base d92d5071905b7639d343a22aacb5ae20e354d017 with the same command and the machine otherwise idle, which the fixer cannot take since it builds only this branch. Choose one: (a) accept the figures as they stand, and have the fixer add to the outcome in `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and to the entry in `docs/research/README.md` that the before runs ran under other load; or (b) have the base runs taken under matching conditions, and have the fixer replace the before figures in the description, the preamble and the index entry with them."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/testkit/scankit/scankit_test.go#TestWalk_FileContents
    summary: No test pins that File.AST keys its cache by mode; collapsing it back to first-mode-wins would hand a full-parse guard an ImportsOnly tree with no Decls, and module-root guards across the repository ask for different modes of the now-shared Files
    fix: "In `TestWalk_FileContents`, make the first `AST` call of the callback `imports := f.AST(t, parser.ImportsOnly)`, ahead of the existing `parser.ParseComments` and mode-0 calls, then assert `len(f.AST(t, 0).Decls) == 1` (the fixture declares `func F() {}`), and that `f.AST(t, 0) != imports`. `parser` is already imported in that file. Unverified: that the new assertions fail when `File.AST` is changed to return the first mode's tree for every mode."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: cmd/lym/norecoverydeny_test.go#TestNoDeniedRecovery_ScannedSurfaceHasNone
    summary: The rewritten text-surface walk, which rests on the Exts [""] trick, has no floor of its own; the one floor is taken over the text walk and the Go walk together, so a text walk that matched nothing would still pass on the Go files alone
    fix: "In `TestNoDeniedRecovery_ScannedSurfaceHasNone`, keep the text walk's count in its own variable and call `scankit.RequireFloor(t, textScanned, 100, \"no-denied-recovery text surfaces\")` on it before summing; the three text roots hold about 220 non-test files today. In `TestWebsterRetiredSteps_ScannedSurfaceHasNone` (`cmd/lym/websterretiredsteps_test.go`), do the same with a floor of 10 and the label `webster retired-steps text surfaces`; its two text roots hold about 25 files today. Keep the existing combined floors."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lym/norecoverydeny_test.go#moduleDirsWithPrefix
    summary: When no directory under internal/ matches the prefixes, moduleDirsWithPrefix returns nil, and scankit.Walk reads an empty Roots as the whole module, so both guards would silently widen to every non-test Go file, where the old loop scanned none
    fix: "In `moduleDirsWithPrefix`, after the loop, call `t.Fatalf` when `dirs` is empty, naming `internalDir` and the prefixes, so a guard whose bound modules are all gone fails instead of scanning the whole module. Both callers, in `cmd/lym/norecoverydeny_test.go` and `cmd/lym/websterretiredsteps_test.go`, take the change through the shared helper."
---

### [MEDIUM] The measurement names no command and no sign that it reached the guards

**Location:** `_lym/landing/summary.md:38`

**Issue:** The goal asks for "two tier1 calls a side with `--gate` naming a landing key, `cmd/lym` alone".
The description says only "the landing run of `cmd/lym`'s tests … as `go test` reports the package time", and `report.md` says "under a finalize call".
Neither names the command, its tier or its key.
The guards are `tiergate.Require(t, 0)` and marked `//lym:only parent-align finalize`, so whether a run executed them at all depends on exactly those details.
No row carries a count of tests run or another sign that the command reached the changed guards, which the rubric's "A measurement that skips the changed path" requires.
The code-scope lens raised the unnamed command as well; it is merged here.

### [MEDIUM] Before and after ran under different load, and the study states the fall as the rank's effect

**Location:** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:13`

**Issue:** The description says: "The two runs before the change ran beside other test runs on the machine; the two after ran alone, so part of the gap is load."
The study's outcome nonetheless says "cmd/lym's package time under a finalize call fell from 19.4 and 21.5 s to 7.7 and 9.0 s".
The index entry says "taking `cmd/lym`'s package time from about 20 s to 8 to 9 s".
Neither carries the set-up difference the description names.
A matching before figure needs a build of the merge base, which the fixer cannot make, so the choice goes to the parent.

### [MEDIUM] Nothing pins the per-mode parse cache on a shared File

**Location:** `internal/testkit/scankit/scankit_test.go#TestWalk_FileContents`

**Issue:** `File` values of module-root walks are now shared across every test in a binary.
Guards in `internal/*` still ask for `ImportsOnly`, mode 0 and other modes.
`File.AST` keeps one parse per mode (diff 004, lines 72-86).
The old cache returned the first parse for every mode, which was harmless only while each walk had its own `File`s.
`TestWalk_FileContents` checks only the package name, which an imports-only tree also holds, and same-mode identity.
The new sharing test compares `SharedMode` only with `SharedMode`.
A regression to first-mode-wins would let a guard pass vacuously on an imports-only tree, landing code it should refuse.

### [LOW] The text-surface walks of the two recovery guards have no floor of their own

**Location:** `cmd/lym/norecoverydeny_test.go#TestNoDeniedRecovery_ScannedSurfaceHasNone`

**Issue:** The `Exts: []string{""}` walk is new in this diff.
`RequireFloor(t, scanned, 20, …)` sums it with the Go-module walk, which alone yields hundreds of files, so a text walk that selected nothing would go unnoticed.
The combined floor existed before, but the walk mechanism it now guards is new, which is why this is LOW.

### [LOW] An empty prefix match widens the Go walk to the whole module

**Location:** `cmd/lym/norecoverydeny_test.go#moduleDirsWithPrefix`

**Issue:** `collect` defaults an empty `Roots` to `"."`.
`moduleDirsWithPrefix` returns nil when no `internal/` directory matches, so `scankit.Walk(t, scankit.Options{Roots: nil}, …)` scans every non-test Go file of the module.
The old per-entry loop scanned none in that case.
Today `webster*`, `shed*` and `loom*` directories exist, so no current run changes, but a rename of the bound modules would silently change what the guards check.

## Rejected

- code-correctness NIT, `tolerantrecords` failing through `File.AST`'s `t.Fatalf` on an unparsable file instead of listing it: the guard's verdict is unchanged (it still fails), the description records the change, and every module Go file is already parsed by other guards that fail the same way.
- code-scope LOW, `t.Parallel` on `TestCrossCompileLinux`: the goal's Aim is to cut `cmd/lym`'s landing time and names the serial guards as a cause; the test is a landing guard (`//lym:only parent-align finalize`), uses no `t.Setenv` or `t.Chdir`, and the description declares the choice, so the Aim licenses it.
- code-scope LOW, `testdataPromptRoots` and `gitexecRunFunctions` reading outside the cache: the goal asks scankit to keep the module's files and their parsed form. `testdataPromptRoots` reads only directory listings, and scankit skips testdata, so no walk API finds them. `gitexecRunFunctions` parses one small package with its test files. Routing either through scankit needs an API the goal does not ask for.

## Focus answers

- **The norecoverydeny and websterretiredsteps walks.** Each guard scans the same files as before.
  The text roots (`contracts/specs`, `contracts/stencils`, `plugins/ly/skills`, `contracts/stencils/webster`) are real directories and hold no testdata or skip-set directory.
  `Exts: [""]` matches every name, and the Prod filter drops `_test.go`, as the old suffix check did.
  The Go walks now skip `internal/shedrecipe/testdata` and `internal/loomrecipe/testdata`, which hold only `.yaml` files, so no `.go` file is dropped.
  The one latent difference is F5.
- **Parse modes and errors.** Verdicts are unchanged.
  No moved guard reads `.Obj` or comment nodes; the only `file.Comments` readers parse for themselves or already used `ParseComments`.
  `findLongLiteralSleep`'s old not-found-on-error path was unreachable, because `f.AST` had already parsed the same file.
  `strictDecodeFindings` sets `Position.Filename` to `rel`, so its text matches the old output, which also parsed under `f.Rel`.
  The `tolerantrecords` parse-error path now ends in `t.Fatalf` (rejected NIT above).
- **Concurrency and sharing.** A search over `_test.go` files found no AST mutation (`SortImports`, `FileExports`, `FilterFile`, `astutil` rewrites, field assignment) and no write into `Data`.
  The `WriteFile` calls into a `root` variable target temp hub roots, never the module tree, so the life-of-binary cache serves nothing stale.
  The `token.FileSet` shared by every mode is safe for concurrent use.
  The per-mode map is read under `mu`, and each parse runs under `sync.Once`.
  Its missing test is F3.
- **Walk and collect.** `filepath.Clean(opts.Base) != Root(t)` sends every fixture base to `diskSource`, and the module root, with or without a trailing slash, to the cache.
  `Lstat` on the root matches `filepath.WalkDir`'s own root handling, and `os.ReadDir` keeps lexical order.
  The new test pins that File values are shared, that the AST is shared in `SharedMode`, and that a fixture base is read afresh.
  It does not pin per-mode keying (F3).
- **Measurement and description.** The figures are not shown to come from the case the goal names, and the load gap is missing from the study (F1, F2).
  The commit message's "Every guard that walks the module through scankit calls t.Parallel" holds: no serial `cmd/lym` test that walks through scankit remains.
- **Completeness.** Every `cmd/lym` test that walks the module through scankit now runs in parallel.
  The serial ones left (`prerunlogging`, `prerunseams`, `sandbox_coverage` and others) read single files or no module tree.
  `TestCrossCompileLinux` is within the Aim (rejected above).
