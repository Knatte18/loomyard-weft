```yaml
lens: repo-invariants
outcome: reported
```

Lens repo-invariants: I checked each card's test seams, test-file tiers, the doc text its change falsifies, and its order against the cards before it.

**Per card, each invariant checked**
- **Card 1:** test seams held, since no shared struct gains a field. Tier tags held: `TestStatusCommitPathspec` stays tier0 and both fabricengine tests stay tier1. The `seedWeftArtifactExcludes` doc comment and both test tables are edited on the card. The doc comment of `TestCommitWeft_SeedsFabricArtifactsOnlyAndIsIdempotent` says "no cross-module pattern" and would go stale. The card edits that test, so this is held and not flagged. Card order held.
- **Card 2:** tier held (`TestLandingRecords` is tier0 in shedrun). Doc text broken: the `internal/shedrun/doc.go` list of the paths and records the package declares misses the kept directory and the two new records. The card lists that file only under Uses (finding 4). Card order held, since `KeptDirRel` comes from card 1.
- **Card 3:** seams held. The new `ParentReviewFiles.Kept` field has no `//lym:seam` test, and `driftwiring_test.go:98` compares whole structs, which a string field does not break. Doc text held: `burlerengine/doc.go` and the `parentreview.go` file comment are edited on the card. Tier tag broken (finding 2). Card order held.
- **Card 4:** seams held. `Deps.KeptDir` is a string, which `NilSeams` skips (`envkit.go` `walkNil`), and `landingDeps` sets it. Tiers held: both edited tests are existing tier0 tests. Doc text held, since `landingshed/doc.go` states nothing the copy step contradicts. Card order held: `KeptDir` and `KeptLandingFixerDirName` come from card 1.
- **Card 5:** seams held. All four `Merge` implementers and the four direct `client.Merge` calls in `TestClient_Calls` (`client_test.go:353,359,367,373`) are on the card. Card order held.
- **Card 6:** tier held, assuming `TestFindLanding` goes in a tier1 file such as `parenttips_integration_test.go`. Card order held.
- **Card 7:** test seams broken (finding 1). Tier held: `TestFinalize_IndexRowOverRealParents` goes in `finalize_queue_integration_test.go`, which is tier1. Card order held: it uses cards 1, 2, 5 and 6, all earlier.
- **Card 8:** tier held (`TestHistoryReads` is tier1). Card order held.
- **Card 9:** doc text broken (finding 3). Tiers held: `TestListLanded` and `TestExtractLanded` are tier0, `TestLandedVerb` is tier1, and their files are unstated. Card order held: it uses cards 2 and 8.
- **Card 10:** held. It edits `PATTERN.md` and three background files with the text the overview declares.

**Findings**

1. **BLOCKING, consistency, card 7 (`internal/landingshed#Deps`).** Card 7 adds three func seams to `landingshed.Deps`: `FindLanding`, `CommitTime` and `IndexRowBase`, and says each may be nil. `envkit.LandingDeps` does not fill them and `envkit`'s `nilLegal` map does not list them. `NilSeams(FullEnv)` will report `Landing.FindLanding`, `Landing.CommitTime` and `Landing.IndexRowBase`. So `TestFullEnv_FillsEverySeam` and `TestNilSeams_SkipsNilLegalPaths` fail at card 7's gate. Card 7 lists both tests only under Uses.
   - Evidence: `internal/testkit/envkit/envkit.go:66-104` (the `nilLegal` map lists every other nil-legal Landing seam, such as `Landing.RecordLanding` and `Landing.LandLocally`), `envkit.go:918-955` (`NilSeams` and `walkNil`), `envkit_test.go:66-70` and `envkit_test.go:209-216`.
   - Fix: add `internal/testkit/envkit#nilLegal` under card 7's **Edit:** with the three `Landing.` paths.
2. **BLOCKING, consistency, card 3 (`internal/burlerengine_test#TestParentAsks_KeptCopies`).** The tier0 test goes in `parentreview_test.go`, whose tests are all tier0. It re-executes `os.Args[0]` through `exec.Command`. `cmd/lym/tierpurity_test.go` bans `exec.Command` in any file of tier0 tests. PATTERN-test-speed also says "A child-process body is no test function: the package's `TestMain` runs it". `TestParentAsks_KeptCopiesHelper` is such a body written as a test function.
   - Evidence: `cmd/lym/tierpurity_test.go:3`, `pattern/PATTERN-test-speed.md:106` and `:246`, `internal/burlerengine/parentreview_test.go:56` and `:82` (tier0).
   - Fix: make the two-process row a tier1 test in a tier1 file, with the child body run from `TestMain` when its environment variable is set.
3. **MEDIUM, consistency, card 9 (`internal/reportcli/doc.go`).** The package doc opens "serves these read-only verbs" and lists `convergence`, `timing`, `cost`, `raddle` and `replies`. Card 9 adds `landed` but lists `internal/reportcli/doc.go` only under Uses. It edits only `Command`'s comment and `internal/reportengine/doc.go`.
   - Evidence: `internal/reportcli/doc.go:1-7`.
   - Fix: move `internal/reportcli/doc.go` to card 9's **Edit:** and add the `landed` verb line.
4. **LOW, consistency, cards 1 and 2 (`internal/shedrun/doc.go`).** The package doc lists the durable and ephemeral paths and records shedrun declares, ending "and the usage directory." Card 1 adds the kept directory accessors and card 2 adds the landing record and index row, but both cards list `internal/shedrun/doc.go` only under Uses.
   - Evidence: `internal/shedrun/doc.go:19-24`.
   - Fix: list `internal/shedrun/doc.go` under **Edit:** on card 2, naming the kept directory, the landing record and the index row.

**Tool calls**
1. Grepped `landingdeps_test.go`, the `//lym:seam internal/landingshed#Deps` markers and envkit's `nilLegal`, to see which tests reflect over `Deps`. The context held `NilSeams` but not the `nilLegal` Landing entries.
2. Grepped `wiring_darn_test.go`, PATTERN-fabric-boundary, `fabricengine/doc.go`, `burlerengine/doc.go`, `shedrun/doc.go` and `landingshed/doc.go` for exclude and doc statements. None of that doc text was read before.
3. Read the opening of `shedrun/doc.go`, the Finalize lines of `landingshed/doc.go` and the verb list of `reportcli/doc.go`, to check the doc text the cards may falsify. None of it was in context.
4. Checked the tier of `finalize_queue_integration_test.go` and the target test files, and searched for seam markers on `ParentReviewFiles` and `pullrequest`, to settle the tier-tag and seam checks.

I created no throwaway repositories.
