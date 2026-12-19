# Card 12 — planglyph-two-flows

**Create:**
- `plan:internal/planglyph#TestGlyphChain_OverOneRealRepository` -> `func TestGlyphChain_OverOneRealRepository(t *testing.T)`
- `plan:internal/planglyph#TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage` -> `func TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage(t *testing.T)`

**Delete:**
- `internal/planglyph/encloseat_integration_test.go`
- `internal/planglyph#TestRealGitDelta`
- `internal/planglyph#TestGitThatGivesNoAnswerIsNoQuarryOutage`
- `internal/planglyph#newDeltaFixtureRepo`
- `internal/planglyph#TestGlyphChain_Delta`
- `internal/planglyph#TestGlyphChain_UnreferencedHandle`
- `internal/planglyph#TestGlyphChain_ReworkGenerations`
- `internal/planglyph#TestGlyphChain_RedundantPackage`
- `internal/planglyph#TestGlyphChain_CallerCoverageTyped`

**Edit:**
- `internal/planglyph#newGlyphChainRepo`
- `internal/planglyph#deltaFixtureRepo`
- `internal/planglyph#deltaFixtureRepo.git`
- `internal/planglyph#deltaFixtureRepo.writeAndCommit`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/planglyph#copyChainFixture`
- `internal/planglyph#bindCardOne`
- `internal/planglyph#requireDoneChecksClean`
- `internal/planglyph#shapeRows`
- `internal/planglyph#fatalTypesLoader`

**After:**
- `11-planglyph-git-classification`

**Intent:** Cut `internal/planglyph`'s eight `tier1` tests to two (D4).

`TestGlyphChain_OverOneRealRepository`, in `glyphchain_integration_test.go`, is the real-git flow.
It builds one repository with `newGlyphChainRepo` over `testdata/glyphchain` and records its base commit.
Its legs run serially as `t.Run` steps over that one copy, and each leg first checks out a branch of its own from the base commit through `deltaFixtureRepo.git` (`checkout -B <leg> <base>`),
so no leg reads another's commits: a shape row's rename and delete legs both target the row's glyph, which an earlier leg's commit would have moved or removed.
The legs, each from the test it replaces:
- delta: each shape row's create, rename and delete legs through the plan gate, a committed edit, handle binding, the on-disk card rewrite and the done checks (`TestGlyphChain_Delta`);
- the unreferenced handle, still bound at record-batch (`TestGlyphChain_UnreferencedHandle`);
- rework generations, with the fixture plan's first card bound and no blocking or `redundant-file-target` finding from `ValidateDispatch` (`TestGlyphChain_ReworkGenerations`);
- redundant package, at the plan gate and after binding, its three cases rows of the leg (`TestGlyphChain_RedundantPackage`);
- typed caller coverage, `caller-uncovered` with a real `go list` load and `delete-before-reference` (`TestGlyphChain_CallerCoverageTyped`), over a `copyChainFixture` copy as today since it runs no git;
- `Delta`'s revision echo and created symbols, a bad revision as `ErrQuarryUnavailable`, `Index.Delta` on an unreadable range, the rename delta's exact-tier pair, and `DetectDrift`'s gate one recognizing a declared rename and repairing an undeclared one, fed quarry's real rename answer (`TestRealGitDelta`'s subtests other than the hostile one);
- `EncloseAt` at a commit for a member line, an import line and a non-Go file (`TestEncloseAt`), whose `gitQueryError` call reaches the full-answer case.
`newGlyphChainRepo` takes the `git init` and identity setup of `newDeltaFixtureRepo` inline, so the package keeps one real-git builder; `newDeltaFixtureRepo` goes.

`TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage`, in `delta_integration_test.go`, is the hostile-git test.
It holds the planted `core.fsmonitor` script and `filter.planted.clean` filter, which must not run, from `TestRealGitDelta`,
and one exec per stand-in `git` shape from `TestGitThatGivesNoAnswerIsNoQuarryOutage`: a git that removes itself and one that kills itself under `Delta`, and a git that removes itself under `EncloseAt`, none an `ErrQuarryUnavailable`.
It builds its repository with `newGlyphChainRepo` too.
`delta_integration_test.go` keeps `deltaFixtureRepo` with its `git` and `writeAndCommit` methods, which both tests use;
its header comment says it holds the hostile-git test and the rig's repository type, and the type's doc comment names `newGlyphChainRepo` as its builder.
Both tests open with `tiergate.Require(t, 1)`.
The real-git flow calls `t.Parallel()`, since it sets no environment variable; its legs do not, since they share one work tree.
The hostile-git test stays serial and its doc comment says so: each stand-in shape replaces the process's `PATH` with `t.Setenv`, since `Delta` and `EncloseAt` reach git through `gitexec` with no per-exec seam.
`encloseat_integration_test.go` is deleted whole; its one test, `TestEncloseAt`, is the `EncloseAt` leg above.
`glyphchain_test.go`'s and `drift_test.go`'s header comments, which name `glyphchain_integration_test.go` and `delta_integration_test.go`, stay true.
`docs/research/no-fake-other-modules/webster-shed.md`'s row naming `fatalTypesLoader` in `glyphchain_integration_test.go` stays true.

Each removed test gets its ledger line in the `planglyph` section, naming the leg that holds it.
The flow builds one repository where the eight tests built one or more each, so the package's `tier1` git calls do not rise; D6's last measurement checks it.

**ImpactSummary:** Eight planglyph tier1 tests become two over one rig; only the package's tier1 test files change, and one tier1 file goes.
