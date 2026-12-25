```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

**List: per change, the affected set**

1. `reportengine.Sources.Records` is now anchor-relative, through `fabricengine.NewAnchoredRecords`.
   - Readers in `runs.go`, `cost.go`, `landed.go`, `landings.go`, `batten.go`, `timing.go`, `timingwaits.go`, `timingstops.go`, `wakes.go`, `stops.go`, `rounds.go`, `fixers.go` and `raddle.go` (`readRunUsage`) all pass `_lym/...` paths without an anchor: covered.
   - `src.Board` and `src.Code` stay on a plain `gitrepo`: covered.
   - Comments of the package's own tests on the fakes that stand for this reader: **not covered**, finding 1.
2. `Geometry.RecordsAnchor` is new.
   - Its only constructor is `reportcli.PrimeGeometry`, which sets it. `retrocli` and `viewcli` build their geometry through that function: covered.
   - `PATTERN-cwd-resolution` names `PrimeGeometry` as that constructor and stays true.
3. `Reader` is split into `Reader` and `CodeReader`.
   - The callers of `PreImageLines` and `BlameLines` go through `src.Code`. The fake `Sources` sets `Code: w.code`, which has both methods: covered.
4. `TreeReader` and `ExtractLanded` are now anchor-relative.
   - The one production caller, `reportcli/landed.go`, is changed. The verb's help says "at their _lym-relative paths", which is now true for every hub: covered.
   - The comment on `landed_test.go`'s `fakeTree`: **not covered**, finding 1.
5. `ComputeSlugFixers` takes the anchored reader.
   - Its one production caller, `gatecli/report.go`, is changed: covered.
   - `PATTERN-pair-remote.md:282` says which tags the reports read, and stays true.
6. The documented contract of `TreeRunRels`, `TreeRunFileRels` and `TreeStatusRel` changed from tree-relative to anchor-relative.
   - The `fabricengine` consumers (`upstreamrun.go`, `snapshotorigin.go`, `codetipsettle.go`, `takeoverwrite.go`) each resolve the anchor themselves: covered.
   - `pairteardown/runread.go` already states that the path lacks the anchor: covered.
   - The doc comment of `battencli/readoptstop.go`'s `childStatusRel`: **not covered**, finding 2.
7. The `.lym-anchor` marker has a new git reader.
   - It is inside `fabricengine`, as `PATTERN-cwd-resolution` requires, and goes through `committedMarker`: covered.
   - No PATTERN change is declared, and none is needed.
8. `tokencount` reads through the anchored reader.
   - `shed.go`, `landed.go`, the header comment and the `ArchiveTrees` doc are updated. The launchers' text and the retro stencil's call are unaffected: covered.
   - The comment on `count_test.go`'s `fakeArchiveTrees`: **not covered**, finding 1.
9. The study's status and outcome changed.
   - The preamble and the index entry both changed and agree in form. The study's body is unchanged, as `PATTERN-research-preamble` requires: covered.
10. Overview docs: `docs/overview.md:353-354` and `1344-1382` describe the reports without stating how paths are resolved, so nothing there went stale.
11. Stencils: none changed. The ones that call `lym report cost`, `lym report timing` and `tokencount` rely on no path shape.
12. Commit messages: both fix commits carry a `Root-Cause:` trailer naming the real defect. There is no departure trailer, and no measured claim.

**Findings**

1. NIT, `consistency`, `internal/reportengine/landed_test.go:221`.
   - Summary: test-support comments still call the record paths "tree-relative", while the diff redefined those same paths as anchor-relative in production.
   - Evidence: `landed_test.go:221` says `fakeTree` is a `TreeReader` over "contents keyed by tree-relative path", but `landed.go`'s `TreeReader` doc now says "Its paths are relative to the anchor of the revision read". The same stale word is at `fake_test.go:418`, `:497` and `:628`, `fixers_test.go:19`, `cost_test.go:29` and `tools/tokencount/count_test.go:487`.
   - Fix: say "anchor-relative" at those sites.
2. NIT, `consistency`, `internal/shedrun/paths.go:575`.
   - Summary: `childStatusRel` in `internal/battencli/readoptstop.go:40` is still documented as "the tree-relative path of the child run's status file". The diff corrected that same description on the shedrun constructors and missed this one.
   - Evidence: the comment line, from a search. I did not open the function body. `battencli/readopt.go:119-125` hands its record paths to `SlugRecordsTags`, which takes anchor-relative paths.
   - Fix: say "anchor-relative" there. The wording predates the diff, so rejecting this as untouched code is also reasonable.

**Tool calls** (4, no throwaway repository created)

1. Repository-wide search for "tree-relative", the path constructors and the new reader's name: my context held no search of comments and docs for the old wording.
2. Search of docs, contracts, stencils and pattern files for the report verbs, `tokencount`, the study and anchor rules: my context held the code callers only.
3. Search for users of the split reader interfaces, plus the `fabricengine` package doc and the `reportcli` test main: my context lacked the test-side `Sources` constructor and the package doc.
4. Filter of the first call's saved output, plus the overview's report section and the pair-remote rule: the first output was truncated, and the second call showed only single lines.
