# Card 3 — scans-take-module-owners

**Create:**
- `plan:cmd/lym#testMainKitOf` -> `func testMainKitOf(dir string) (importPath, kitDir string)`
- `plan:cmd/lym#moduleHermeticToken` -> `const moduleHermeticToken = "testmain.Main("`
- `plan:cmd/lym#moduleTempDir` -> `const moduleTempDir = scankit.NetworkModuleDir + "/internal/tempdir/"`
- `plan:internal/fslink_test#moduleLinkDir` -> `const moduleLinkDir = scankit.NetworkModuleDir + "/internal/links/"`

**Edit:**
- `cmd/lym#kitImportName` -> `func kitImportName(file *ast.File, importPath string) string`
- `cmd/lym#declaresTestMain`
- `cmd/lym#tmuxIsolationFailures`
- `cmd/lym#TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain`
- `cmd/lym#TestTmuxIsolation_FixtureTrees`
- `cmd/lym#TestHermeticGitEnv_GitSpawningPackagesHaveTestMain`
- `cmd/lym#bareTempFailures`
- `cmd/lym#TestBareTemp_FixtureTrees`
- `internal/fslink_test#linkCallFailures`
- `internal/fslink_test#TestFslinkOnly_FixtureTrees`
- `pattern/PATTERN-lym-files.md`

**After:**
- `2-module-go-mod-guard`

**Intent:** The scans that walk the whole repository already see `lymnet/`, so they apply the module's owners there before it holds its first test package.

- **Test main.** `testMainKitOf` returns the kit a package directory must run through:
  the import path of `lymnet/testkit/testmain` for a directory at or under `lymnet`, and `tmuxkit`'s import path and own directory for any other.
  The module's kit has no own directory there, since its tests are external and call it by its package name.
  `declaresTestMain` and the failure lines use that kit, so a lym package calling the module's test main still fails.
- **Hermetic git.** A package under `lymnet` counts as hermetic when a test file of it contains `moduleHermeticToken`,
  since the module's test main sets the hermetic git environment itself.
  A lym package still needs `hermeticPresenceToken`.
  The failure line for a package under `lymnet` names `testmain.Main` as the fix.
- **Temp directories.** `bareTempFailures` also passes over `moduleTempDir`, and for a file under `lymnet` its line names `tempdir.Make` as the fix.
- **Links.** `linkCallFailures` also passes over `moduleLinkDir`, and for a file under `lymnet` its line names the module's `links` package.

Every directory or import path of the module here is built from `scankit.NetworkModuleDir` or `scankit.NetworkModulePath`.

What the change lets through is bounded to the two named owner directories and, for the test main, to directories under `lymnet`.
The "Temp root" and "Filesystem links" sections of `pattern/PATTERN-lym-files.md` name the module's owner beside lym's where they describe the two scans.

Tests, all `tier0`, adding under 1 second to one `tier0` run.
`TestTmuxIsolation_FixtureTrees` gains rows:
a `lymnet` package calling `testmain.Main` passes, one with a bare `TestMain` fails, and a lym package calling `testmain.Main` fails.
`TestBareTemp_FixtureTrees` and `TestFslinkOnly_FixtureTrees` each gain a row inside the module's owner that passes and one elsewhere in `lymnet` that fails.

**ImpactSummary:** Four whole-tree guards gain the module's owners; their verdict on every existing lym file is unchanged.
