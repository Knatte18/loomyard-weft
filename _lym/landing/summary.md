# cmd/lym guards share one parse of the module and run in parallel

`cmd/lym`'s source guards each walked and parsed the module again,
and about twenty of them ran serially,
which made `cmd/lym` one of the slowest packages in a landing test run.
This change makes `scankit` read and parse each module file once per test binary,
and lets the guards that read it run in parallel.
No guard's check changes what it reports.
It is rank 7 of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`.

Measured `cmd/lym` package time, two runs each side, `cmd/lym` alone:
19.4 s and 21.5 s before, 7.7 s and 9.0 s after.
The two before runs ran beside other test runs and the two after runs ran alone, so part of the fall is load.
The study's outcome and its entry in `docs/research/README.md` record these figures with the same note,
and the study is marked acted on.

## What changes

`internal/testkit/scankit`:

- A walk whose base is the module root reads each directory listing and file through a tree kept for the life of the test binary,
  so every such walk yields the same `*File` values.
  A walk over any other `Base` still reads from disk on each call.
- `File.AST` caches one parse per mode behind a `sync.Once`, safe for concurrent use.
  It previously cached only the first parse and returned it for every later mode,
  so an `ImportsOnly` parse taken first was handed back to a caller asking for a full parse.
- All parses of a file share one `token.FileSet`, which `File.FileSet` now returns before any parse too.
- New `SharedMode` (`ParseComments | SkipObjectResolution`) is the mode the guards agree on, so one parse serves all of them.
- `Walk` collects with its own recursive walk instead of `filepath.WalkDir`, so listings come from the shared tree.
  Order stays lexical; a root that names a file yields that file when it matches.
- `File` is documented as read-only: a caller never changes `Data` or a returned tree.

`cmd/lym` guards:

- Every guard that walks the module through `scankit` calls `t.Parallel`,
  and every such guard that parses asks for `scankit.SharedMode`;
  guards that read only `f.Data`, such as `TestTierTags_OneTierPerTestFile` and the `TestVerifiedTree_*` guards, parse nothing.
  `boardguard_test.go` and `nocgo_test.go` move from `parser.ImportsOnly` to `SharedMode`:
  each now gets the full shared parse rather than an imports-only one.
  `TestCrossCompileLinux`, the longest serial test, runs in parallel too.
- Helpers that parsed a file's bytes themselves now take the shared `*token.FileSet` and `*ast.File`:
  `goLiteralHits`, `findLongLiteralSleep`, `strictDecodeFindings`, `tierPurityFailures`,
  `scanDeniedRecoveryGoFile` and `scanRetiredStepsGoFile`.
  Their table tests parse their fixtures in `SharedMode`.
- `TestNoDeniedRecovery_ScannedSurfaceHasNone` and `TestWebsterRetiredSteps_ScannedSurfaceHasNone`
  replace their own `filepath.WalkDir` loops with `scankit.Walk`.
  The new `moduleDirsWithPrefix` lists the matching `internal/` directories and fails when none matches,
  since a walk given no roots would scan the whole module.
  Each text-surface walk gets its own floor (100 and 10 files),
  so a text walk that matches nothing fails instead of passing on the Go files alone.

## Design decisions

- The shared tree is never invalidated.
  A test that writes into the module root during the binary's run would see stale listings and contents;
  tests that build their own trees pass `Base` and read afresh.
- Parallel guards rely on the read-only rule above; nothing enforces it.
  A guard that mutates a shared tree, for example with `ast.Inspect` rewrites, would corrupt every other guard's view.
- `findLongLiteralSleep` used to ignore a parse error and report no sleep;
  it now uses the shared parse, so a file that fails to parse fails the guard through `File.AST`.
- The text-surface walks in the two recovery guards now apply `scankit`'s shared skip set
  (`.git`, `_lym`, `.lym`, `.scratch`, `testdata` and the like), which their old `filepath.WalkDir` loops did not.
  No directory under `contracts/specs`, `contracts/stencils` or `plugins/ly/skills` is in that set today.

## To check by hand

- The before and after figures above were not taken under equal load:
  the study's outcome and `docs/research/README.md` state the load gap beside the figures,
  but the share of the fall due to load is not measured.
- Run `cmd/lym`'s tests with `-race` once, since the shared `File` values are now read from parallel tests.

## Merge danger

**Door:** two-way
**Blast radius:** scankit

The change touches `internal/testkit/scankit`, `cmd/lym`'s `_test.go` files and two research documents;
no production binary changes, and a revert undoes it.
Every module-root walk in a test binary reads through that binary's shared tree;
walks given their own `Base` read from disk.
A defect in the shared tree or the per-mode cache would make guards pass or fail on the wrong files or the wrong parse,
and a guard that mutates a shared `File` would break other guards nondeterministically under `t.Parallel`.
`scankit_test.go` pins that walks over the module root share `File` values and parses,
that walks over another base do not, and that each mode gets its own parse.
