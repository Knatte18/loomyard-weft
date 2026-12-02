```yaml
lens: affected-set
outcome: reported
```

affected-set lens: what each card's change forces outside the card, and which cards cover each part.

**Per change: the set found and the cards that cover it**

- **Card 1, `statusCommitPathspec` and `commitRunStatus` stage `_lym/kept`.** Set: `TestStatusCommitPathspec`, both callers of `commitRunStatus` (`landingDeps`' `CommitStatus` closure and `recordHeldLanding`), `aheadawait_integration_test.go:109` (return shape unchanged), `internal/loomcli/doc.go`. Covered by card 1, and by card 7 for the reaching test.
- **Card 1, `PathsOutsideRunRecords` gains `KeptDir`.** Set: `TestPathsOutsideRunRecords` and the doc comment. Covered by card 1.
- **Card 1, new exclude line in `seedWeftArtifactExcludes`.** Set:
  - `TestCommitWeft_SeedsFabricArtifactsOnlyAndIsIdempotent`, which compares the exact line count. It is the only test asserting exclude lines.
  - `TestCommitWeft_MachineLocalArtifactsNeverEnterWeftTreeAtNestedAnchor`.
  - The function's doc comment.
  - `docs/overview.md:253`, which says the records repository's exclude is seeded with `.lym/`.
  - Card 1 covers everything except the `docs/overview.md` line.
- **Card 1, the new tracked `_lym/kept/` subtree.** Set: the "Artifacts location" table in `docs/overview.md:170-178`, which lists each `_lym/` subtree (`_lym/usage/` has a row), and `pattern/PATTERN-run-records.md`. Card 10 covers the PATTERN background; no card adds the table row.
- **Card 2, new index row format.** Set: `pattern/PATTERN-sole-parsers.md`. Covered by card 10.
- **Card 3, `ParentReviewFiles` gains `Kept`, and the record and reports become tracked.** Set:
  - Callers through `ParentReviewFilesOf`: `driftwiring.go:177`, `parentseatwiring.go:96`, `loomcli/parentreview.go:322`, `shedadapters/roundcontext.go:239`, `parentseat.go:58`.
  - Readers through `ReadParentAsks`: `driftengine` `judgeparent.go:84,131` and `verify.go:865`, `shedadapters` `bouncer.go:1195`, `parentseat.go:116` and `roundcontext.go:76`, `loomcli/parentreview.go:201`.
  - The struct-equality assertion at `driftwiring_test.go:98`, which still holds because both sides come from `ParentReviewFilesOf`.
  - The `parentreview.go` file comment and `burlerengine/doc.go`.
  - No pattern or spec text calls the record untracked (the search found none).
  - Card 3 covers all of it.
- **Card 4, `runFixReview` re-signed.** Set: its one production caller, `Finalize.judgeFixerChange`; no test calls it. Covered by card 4.
- **Card 4, `Deps.KeptDir` (a string field).** `envkit.NilSeams` does not check string fields. Held.
- **Card 5, `pullrequest.API.Merge` re-signed.** Set:
  - Implementers: `Client.Merge`, `prkit.API.Merge`, `landingshed` `fakePullRequestAPI.Merge`, `pairteardown` `closeRecordingAPI.Merge`.
  - Callers: `Finalize.mergeOnGitHub` (`finalize_pr.go:503`) and four single-value call sites in `client_test.go:353,359,367,373`.
  - Card 5 covers the whole set: every implementer and caller, with `TestClient_Calls` in its Edit list.
- **Card 7, new func seams on `landingshed.Deps` (`FindLanding`, `CommitTime`, `IndexRowBase`).** Set:
  - `landingDeps`, covered.
  - `memberLandingDeps`, which goes through `landingDeps` at `landingdeps.go:482`, covered.
  - `TestLandingDeps_EveryFieldPopulated`, covered.
  - `internal/testkit/envkit/envkit.go#LandingDeps` and `nilLegal`: not covered. `TestFullEnv_FillsEverySeam` runs `NilSeams(FullEnv)`, which reports every nil func field under `Landing.*`.
- **Card 9, new `lym report landed` verb.** Set:
  - `reportcli.Command` and its doc comment, covered.
  - `internal/reportengine/doc.go`, covered.
  - `docs/overview.md` lines 327 and 898, covered (Extends).
  - `internal/reportcli/doc.go`, whose package doc lists every report verb at lines 1-7: listed only under Uses, not Edit. Missed.
- **Card 10, PATTERN overview lines and backgrounds.** Set: `PATTERN.md` and the three background files. Covered.

**Findings**

1. **BLOCKING, design — card 7 (`07-finalize-index-row.md`), `internal/testkit/envkit#LandingDeps`.**
   - Summary: card 7 adds three nil-able func seams to `landingshed.Deps` but edits neither `envkit.LandingDeps` nor `nilLegal`. `TestFullEnv_FillsEverySeam` will then report `Landing.FindLanding`, `Landing.CommitTime` and `Landing.IndexRowBase` and fail. The card lists the envkit tests under Uses and claims every struct-literal test runs with the seams nil.
   - Evidence: `internal/testkit/envkit/envkit.go:65-80` (`nilLegal`), `:918-950` (`NilSeams`/`walkNil` report nil `reflect.Func`), `:209-230` (the `LandingDeps` literal); `internal/testkit/envkit/envkit_test.go:66-70`.
   - Fix: add `internal/testkit/envkit#LandingDeps` to card 7's Edit list and fill the three seams with stand-ins, or add the three dotted paths to `nilLegal` with the documented nil default.
2. **LOW, consistency — card 9 (`09-report-landed.md`), `internal/reportcli/doc.go`.**
   - Summary: the reportcli package doc lists every `lym report` verb, and card 9 names this file only under Uses, so `landed` stays missing from it.
   - Evidence: `internal/reportcli/doc.go:1-7`.
   - Fix: move `internal/reportcli/doc.go` to Edit and add the `lym report landed [--slug &lt;slug&gt;] [--tag &lt;tag&gt;] [--extract &lt;dir&gt;]` line.
3. **LOW, consistency — card 1 (`01-kept-directory.md`), `docs/overview.md`.**
   - Summary: D1's new tracked `_lym/kept/` subtree and its records-side exclude line falsify two passages of `docs/overview.md`, and no card names them.
     - The "Artifacts location" table lists each `_lym/` subtree (lines 170-178), and `_lym/kept/` gets no row.
     - Line 253 says the records repository's exclude is seeded with `.lym/` and does not mention the kept temp-file line.
   - Evidence: `docs/overview.md:170-178` and `:253`.
   - Fix: add a `_lym/kept/` row to the table, and name the kept `.tmp-*` exclude line at line 253, on card 1 or card 9 (which already Extends `docs/overview.md`).

**Tool calls**

1. Grep for `runFixReview` in tests and for every `Merge` implementer and caller, plus exclude-line asserts and docs: the pre-read grep excluded test files and the docs.
2. `docs/overview.md:248-256`, report-verb catalogs, and parent-review or status-commit doc text: docs outside the manifest.
3. `internal/reportcli/doc.go:1-14`, plus doc.go text on asks and fixer reports: package docs not read before.
4. `docs/overview.md:160-180`: the `_lym/` artifacts table, not read before.

I created no throwaway repositories.
